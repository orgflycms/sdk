---
name: flycms-integration
description: Связать магазин на flycms с внешней системой плагином (SDK v0.5.0) — выгрузка заказов в CRM/1С/службу доставки через api.OnOrder, приём данных на открытых адресах /x/<плагин>/ (api.HandlePublic), запись каталога через api.Catalog(), исходящий HTTPS-клиент, TLS и корень Минцифры. Использовать для задач «выгружать заказы в CRM», «обмен с 1С», «вебхук», «синхронизировать остатки».
---

# flycms-integration — связь с внешней системой

Сначала прочитайте скил `flycms-plugin` (каркас, песочница, `recover()` в
горутинах, упаковка). Всё ниже — только то, что есть в `sdk.go` v0.5.0.
Методы `OnOrder`, `HandlePublic`, `PublicURL`, `Catalog` появились в v0.4.0,
`Mail`, `Setting`, `Log` — в v0.5.0: укажите минимальную версию магазина в
README плагина.

## Выбор направления

| Что нужно | Как |
|---|---|
| магазин → внешняя система (новый заказ, оплата, смена статуса) | `api.OnOrder` + исходящий `http.Client` |
| внешняя система → магазин (вебхук, обмен 1С, фид) | `api.HandlePublic` |
| внешняя система меняет каталог | `HandlePublic` + `api.Catalog()` |
| периодическая выгрузка/опрос | фоновая горутина `go func(){…}()` со `time.Sleep` |
| трек-номер обратно в заказ | **нет в контракте** — храните у себя в `api.DB()` |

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
- В `e.Order`: контакты (`Customer`, `Phone`, `Email`), `Items`
  (`ProductExternal`, `OfferExternal` — внешние коды), `Fields` (смысл поля — из
  `Role`, коды полей у каждого магазина свои), `Delivery`, `Payment`. Деньги —
  в копейках у строк с `ParentID == 0`. Профиля покупателя в событии нет (он под
  `customers:read`).
- Письмо, которое нужно доставить наверняка, шлите `api.Mail` из `OnOrder`:
  ошибка повторит событие.

## Внешняя система → магазин: `api.HandlePublic`

Адрес живёт под `/x/<плагин>/…` без входа в админку:
`api.HandlePublic("POST /exchange", h)` → `https://shop.ru/x/studio.onec/exchange`.
Показать владельцу полный адрес — `api.PublicURL("/exchange")` (зовите при
показе страницы, не в `Init`; пока «Адрес магазина» не задан — только путь).
Адрес — контракт: вписанный в 1С не меняйте.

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

```go
api.HandlePublic("POST /hook", func(w http.ResponseWriter, r *http.Request) {
	secret, err := api.Setting(r.Context(), "secret")
	if err != nil || secret == "" {
		http.Error(w, "not configured", http.StatusServiceUnavailable)
		return
	}
	got := r.Header.Get("X-Signature")
	if subtle.ConstantTimeCompare([]byte(got), []byte(secret)) != 1 {
		http.Error(w, "forbidden", http.StatusForbidden)
		return
	}
	body, err := io.ReadAll(io.LimitReader(r.Body, 8<<20))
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
Подробности и ограничения — `flycms-import`.

## Исходящие запросы, TLS, Минцифры

Только урезанный клиент `net/http`: `http.Client{Timeout: …}`,
`http.NewRequestWithContext(ctx, …)`. Нет `DefaultClient`, `Proxy`, `DialContext`,
своего `RoundTripper`. Сервис за сертификатом НУЦ Минцифры (Т-Банк, часть
российских API): корня нет в хранилище сервера. Положите PEM **строкой в
коде** (файлов у плагина нет), затем:

```go
pool := x509.NewCertPool()
pool.AppendCertsFromPEM([]byte(mincifryRootPEM))
client := &http.Client{
	Timeout:   15 * time.Second,
	Transport: &http.Transport{TLSClientConfig: &tls.Config{RootCAs: pool}},
}
```

Образец — `engine/testdata/plugins/flycms.tbank/cert.go` (в репозитории ядра).
`InsecureSkipVerify` в `tls.Config` разрешён, но не используйте: он отключает проверку сертификата, модератор читает код. Клиентский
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

- [ ] `access` содержит ровно нужные группы (`orders:read`, `catalog:write`…).
- [ ] `OnOrder` идемпотентен, укладывается в 15 с, вид незнакомый — `return nil`.
- [ ] Каждый `HandlePublic` проверяет вызывающего; GET ничего не меняет.
- [ ] Все исходящие запросы с `Timeout` и `ctx`; `InsecureSkipVerify` не используется.
- [ ] Каждая горутина — `defer recover()`.
- [ ] README: к каким внешним сервисам ходит, минимальная версия магазина.
- [ ] Прогнан `flycms-check`.
