---
name: flycms-integration
description: Связать магазин на flycms с внешней системой плагином (SDK v0.6.0) — выгрузка заказов в CRM/1С/службу доставки через api.OnOrder, запись трек-номера через api.SetShipment, приём данных на открытых адресах /x/<плагин>/ (api.HandlePublic), запись каталога через api.Catalog(), исходящий HTTPS-клиент и встроенный в ядро корень удостоверяющего центра. Использовать для задач «выгружать заказы в CRM», «обмен с 1С», «вебхук», «синхронизировать остатки», «передать трек-номер».
---

# flycms-integration — связь с внешней системой

Сначала прочитайте скил `flycms-plugin` (каркас, песочница, `recover()` в
горутинах, упаковка). Всё ниже — только то, что есть в `sdk.go` v0.6.0.
Методы `OnOrder`, `HandlePublic`, `PublicURL`, `Catalog` появились в v0.4.0,
`Mail`, `Setting`, `Log` — в v0.5.0, `SetShipment`, `ErrNoShipment`, право
`mail:send` и корень удостоверяющего центра в клиенте HTTP — в v0.6.0: укажите минимальную
версию магазина в README плагина.

## Выбор направления

| Что нужно | Как |
|---|---|
| магазин → внешняя система (новый заказ, оплата, смена статуса) | `api.OnOrder` + исходящий `http.Client` |
| внешняя система → магазин (вебхук, обмен 1С, фид) | `api.HandlePublic` |
| внешняя система меняет каталог | `HandlePublic` + `api.Catalog()` |
| периодическая выгрузка/опрос | фоновая горутина `go func(){…}()` со `time.Sleep` |
| трек-номер обратно в заказ | `api.SetShipment(ctx, orderID, track)` (нужен `orders:read`, v0.6.0) |

## Магазин → внешняя система: `api.OnOrder`

Нужна группа `orders:read` в `plugin.json`, иначе плагин не загрузится
(«OnOrder требует orders:read»). Подписка одна на плагин, вызывается из `Init`.

```go
api.OnOrder(func(ctx context.Context, e *sdk.OrderEvent) error {
	if e.Kind != sdk.OrderPaid {
		return nil // виды только добавляются: незнакомый пропускайте
	}
	return crm.Send(ctx, e.ID, e.Order) // e.ID — ключ идемпотентности
})
```

- Виды (`Kind`): `sdk.OrderCreated`; `sdk.OrderStatus` (`PrevStatus` → `Status`),
  в том числе `new → paid` оплатой; `sdk.OrderPaid` — оплачен полностью;
  `sdk.OrderChanged` (с v0.6.0) — владелец изменил состав или суммы заказа
  (`PrevStatus` пусто, в `Order` — новый состав и суммы). Заказ на 0 ₽ даёт
  `created` и `status → paid`, без `paid`. Если правка уменьшила сумму до
  оплаченной и перевела заказ в «Оплачен», в одной фиксации события идут
  `changed`, `paid`, `status`. Событие `paid` может прийти по одному заказу
  второй раз (правка подняла итог, покупатель доплатил разницу) — обработчик
  должен быть к этому готов. Виды только добавляются: незнакомый пропускайте.
- Доставка «хотя бы раз», по возрастанию `ID`, **по одному**. Ошибка, паника или
  15 с без ответа — тот же `ID` повторится позже (1 мин, 5, 15, 1 ч, 3 ч, потом
  раз в 6 ч). **Обработчик должен выдерживать повтор**: храните последний
  обработанный `e.ID` в своей таблице (`api.DB()`) или шлите `e.ID` как ключ
  идемпотентности в запросе к системе. Событие, на котором плагин ошибается
  72 ч, пропускается — видно владельцу.
- Истории нет: первая подписка начинается с текущих событий.
- Укладывайтесь в 15 с; передавайте `ctx` в `http.NewRequestWithContext`.
  Долгую работу не делайте в обработчике — возвращайте ошибку, повтор придёт.
- **Настройка пуста, ошибки нет** (адрес или секрет ещё не заполнили) — это
  ещё не настроено, а не «выключено». Решите явно: вернуть ошибку, чтобы
  событие не потерялось (ядро повторит его до 72 ч, но очередь плагина
  встанет), или пропустить (`return nil`) и записать один раз в `api.Log`.
  Молча пропускать нельзя: владелец не узнает, что выгрузка не работала.
- В `e.Order`: контакты (`Customer`, `Phone`, `Email`), `Items`
  (`ProductExternal`, `OfferExternal` — внешние коды), `Fields` (смысл поля — из
  `Role`, коды полей у каждого магазина свои), `Delivery`, `Payment`. Деньги —
  в копейках у строк с `ParentID == 0`. Профиля покупателя в событии нет (он под
  `customers:read`).
- Письмо, которое нужно доставить наверняка, шлите `api.Mail` из `OnOrder`:
  ошибка повторит событие. Для `api.Mail` с v0.6.0 нужно право `"mail:send"` в
  `plugin.json` и согласие владельца (можно слать на любой один корректный
  адрес).

### Трек-номер обратно в заказ: `api.SetShipment` (v0.6.0)

`api.SetShipment(ctx context.Context, orderID int64, track string) error` пишет
номер отправления перевозчика в отгрузку заказа (виден владельцу, покупателю в
кабинете, на «Спасибо» и в письмах).

- Доступен только для заказов, чья отгрузка выбрана с обработчиком доставки
  **этого же плагина** (`<плагин>/<код>`). Чужой заказ, доставка ядра и
  отменённая отгрузка возвращают `sdk.ErrNoShipment`.
- Нужны группа `orders:read` в `plugin.json`, включённая владельцем, и
  действующая лицензия магазина; срок — до 10 с.
- `track` — одна строка до 100 знаков (UTF-8), непустая, без переводов строки и
  управляющих символов; вызов идемпотентен (повтор того же номера — без ошибки,
  новый заменяет прежний); статус отгрузки плагин не меняет.
- **Важно для `OnOrder`:** проверяйте `errors.Is(err, sdk.ErrNoShipment)` и **не**
  возвращайте её из `OnOrder`, иначе событие будет повторяться 72 часа и запрёт
  очередь; временные ошибки (лицензия, выключенное право, база) возвращайте для
  повтора.

Мини-связка: свой способ доставки регистрируется в `Init`, а трек пишется на
`OrderCreated`, когда заказ оформлен именно с ним.

```go
func Init(api sdk.API) error {
	api.RegisterDelivery("door", sdk.DeliveryHandler{
		Title: "Акме: курьер",
		Settings: []sdk.Field{
			{Key: "rate", Label: "Тариф, коп.", Kind: "number", Required: true},
		},
		Quote: func(ctx context.Context, r *sdk.DeliveryRequest) (sdk.DeliveryQuote, error) {
			rate, err := strconv.ParseInt(r.Settings["rate"], 10, 64)
			if err != nil || rate <= 0 {
				return sdk.DeliveryQuote{}, errors.New("тариф не задан") // способ скрыт, причина — в журнале
			}
			return sdk.DeliveryQuote{Price: rate, MinDays: 1, MaxDays: 3}, nil
		},
	})
	api.OnOrder(func(ctx context.Context, e *sdk.OrderEvent) error {
		if e.Kind != sdk.OrderCreated || e.Order.Delivery.Handler != api.Name()+"/door" {
			return nil // не наш заказ или не тот вид — пропускаем
		}
		track := "ACME-" + strconv.FormatInt(e.Order.ID, 10)
		err := api.SetShipment(ctx, e.Order.ID, track)
		if errors.Is(err, sdk.ErrNoShipment) {
			return nil // отгрузка уже не наша — повтор не поможет
		}
		return err // временная ошибка — ядро повторит событие
	})
	return nil
}
```

## Внешняя система → магазин: `api.HandlePublic`

Адрес живёт под `/x/<плагин>/…` без входа в админку, где `<плагин>` — полное
имя с точкой: `api.HandlePublic("POST /exchange", h)` →
`https://shop.example/x/studio.onec/exchange`; для `acme.crm_sync` это
`/x/acme.crm_sync/exchange`, а не `/x/crm_sync/exchange`. Показать владельцу
полный адрес — `api.PublicURL("/exchange")` (зовите при показе страницы, не в
`Init`; пока «Адрес магазина» не задан — только путь). `RegisterSettings.Hint`
статичен: домен в нём не появится — показывайте `PublicURL` на своей странице,
а без страницы впишите путь `/x/<плагин>/…` в `Hint` и README. Адрес —
контракт: вписанный в 1С не меняйте.

**Вызывающего проверяет плагин** — ядро пускает всех. Логин/пароль или
секрет вебхука — в `RegisterSettings` (`Kind: "password"`), читать через
`api.Setting(ctx, key)`; сравнение — `subtle.ConstantTimeCompare`. Не удалось
прочитать настройку (ошибка) — отвечайте 5xx, а не «пароль пуст».

Что держит ядро: куки не приходят и не уходят; тело до 8 МиБ (больше — 413 без
вызова плагина); 120 запросов/мин с адреса и 4 одновременно на плагин; срок
60 с (смотрите `ctx.Done()` в длинных циклах); POST со страницы чужого сайта —
403; GET не должен менять каталог. Ответ — только данные: `text/plain`,
`application/json`, `application/xml`, `text/xml`, `text/csv`, `application/pdf`,
картинки png/jpeg/gif/webp. HTML, JS, SVG — 500; перенаправлений нет.

Вебхук с подписью тела (HMAC-SHA256, формат `sha256=<hex>`):

```go
api.HandlePublic("POST /hook", func(w http.ResponseWriter, r *http.Request) {
	secret, err := api.Setting(r.Context(), "webhook_secret")
	if err != nil || secret == "" {
		http.Error(w, "not configured", http.StatusServiceUnavailable)
		return
	}
	body, err := io.ReadAll(io.LimitReader(r.Body, 8<<20))
	if err != nil {
		http.Error(w, "body", http.StatusBadRequest)
		return
	}
	mac := hmac.New(sha256.New, []byte(secret))
	mac.Write(body)
	want := "sha256=" + hex.EncodeToString(mac.Sum(nil))
	if subtle.ConstantTimeCompare([]byte(r.Header.Get("X-Signature")), []byte(want)) != 1 {
		http.Error(w, "forbidden", http.StatusForbidden)
		return
	}
	// разбор body, запись в api.Catalog() или свои таблицы
	w.Header().Set("Content-Type", "application/json")
	w.Write([]byte(`{"ok":true}`))
})
```

### Обмен с 1С (CommerceML)

Адрес `GET/POST /exchange`, режимы `mode=checkauth|init|file|import`. Basic через
`r.BasicAuth()`; на `checkauth` — `success\nsid\n<сессия>\n`; на `init` —
`zip=no\nfile_limit=8388608\n` (1С режет файл частями по `file_limit`, до 8 МиБ).
Разбор XML — `encoding/xml`, в памяти (файлов нет); запись — `api.Catalog()`
(см. `flycms-import`). Адрес — только по `https://`.

## Запись в каталог: `api.Catalog()`

Нужна группа `catalog:write` и согласие владельца; плюс действующая лицензия
магазина. Методы: `Product`, `SaveProduct`, `SaveOffer`, `SetPrice`, `SetStock`.
Внешний код (GUID 1С, id МойСклад) обязателен, до 200 знаков, не `id:…`; у
предложения — уникальный во всём магазине (у 1С «товар#характеристика»).
Отдельного чтения предложения нет: `SaveOffer` перезаписывает все его поля.
Подробности и ограничения — `flycms-import`.

## Исходящие запросы, TLS и доверие

Только урезанный клиент `net/http`: `http.Client{Timeout: …}`,
`http.NewRequestWithContext(ctx, …)`. Нет `DefaultClient`, `Proxy`, `DialContext`,
своего `RoundTripper`.

- **Корень отдельного удостоверяющего центра (с v0.6.0 вшит в ядро).** `http.Get`, `http.Client` без
  своего `Transport` и `http.Transport` без `TLSClientConfig.RootCAs` проверяют
  серверы по системным корням магазина **и** встроенному корню этого центра
  (до 27.02.2032): часть банков и госсервисов работает без
  вшивания PEM в плагин. Если задан свой `TLSClientConfig.RootCAs`, корень ядра
  не добавляется.
- **Поддержка магазинов старее v0.6.0 или свой корень:** положите PEM **строкой
  в коде** (файлов у плагина нет), затем:

```go
pool := x509.NewCertPool()
pool.AppendCertsFromPEM([]byte(mincifryRootPEM))
client := &http.Client{
	Timeout:   15 * time.Second,
	Transport: &http.Transport{TLSClientConfig: &tls.Config{RootCAs: pool}},
}
```

PEM можно скачать с сайта удостоверяющего центра и держать строкой в константе.
`InsecureSkipVerify` в `tls.Config` разрешён, но не используйте: он отключает
проверку сертификата, модератор читает код. Клиентский
сертификат — `tls.X509KeyPair` из PEM в памяти. Нет `tls.LoadX509KeyPair`,
`x509.SystemCertPool`, колбэков в `tls.Config`. Поля `Transport` задаются до
первого запроса. Тело исходящего запроса читается в память целиком.

## Фоновая работа

Опрос и выгрузка по расписанию — горутиной-литералом со `time.Sleep`, первой
строкой `defer recover()`:

```go
go func() {
	defer func() {
		if r := recover(); r != nil {
			api.Log("синхронизация: " + fmt.Sprint(r))
		}
	}()
	for {
		pull(ctx)
		time.Sleep(10 * time.Minute)
	}
}()
```

Пишите в журнал через `api.Log` («выгружено 120 товаров», «CRM ответила
503»): до 60 строк в минуту, секреты и токены не пишите. Ошибки, нужные
владельцу, показывайте на странице плагина (`flycms-admin`).

## Секреты

Ключи API, пароли — только `RegisterSettings` с `Kind: "password"`; не
хардкодьте, не пишите в `Log`, не кладите в свои таблицы без нужды.

## Чек-лист перед сдачей

- [ ] `access` содержит ровно нужные группы (`orders:read`, `catalog:write`, `mail:send`…).
- [ ] `OnOrder` идемпотентен, укладывается в 15 с, вид незнакомый — `return nil`.
- [ ] При `api.SetShipment`: `errors.Is(err, sdk.ErrNoShipment)` не возвращается из `OnOrder`.
- [ ] Каждый `HandlePublic` проверяет вызывающего; GET ничего не меняет.
- [ ] Все исходящие запросы с `Timeout` и `ctx`; `InsecureSkipVerify` не используется; корень удостоверяющего центра вшивается только при поддержке `< v0.6.0`.
- [ ] Каждая горутина — `defer recover()`.
- [ ] README: к каким внешним сервисам ходит, минимальная версия магазина.
- [ ] На тестовом магазине через MCP: открытый адрес отвечает
      (`plugin_request` с `"public": true`), событие дошло (`list_plugins` —
      курсор `order_events`), `plugin_errors` без `order` и `panic`.
- [ ] Прогнан `flycms-check`.
