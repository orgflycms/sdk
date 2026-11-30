---
name: flycms-admin
description: Своя страница, раздел или отчёт в админке магазина на flycms плагином (SDK v0.6.0) — api.Menu/Handle/Path/Page под /admin/x/<плагин>/, HTML-first разметка в классах админки, строгий CSP без скриптов и inline-стилей, настройки плагина (RegisterSettings/Setting), журнал (Log), письма (Mail с правом mail:send). Использовать для задач «страница/отчёт/раздел в админке», «форма настроек плагина», «отправить отчёт на почту».
---

# flycms-admin — страницы плагина в админке

Сначала `flycms-plugin` (каркас, песочница). Минимальный образец —
`sdk/example/`: пункт меню и страница. Ниже — самодостаточные фрагменты
таблицы, формы и настроек; полный плагин ядра для работы не нужен. Настройки,
журнал и письма — v0.5.0; право `mail:send` и отправка на любые адреса —
v0.6.0: укажите минимальную версию магазина в README плагина.

## Каркас страницы

```go
func Init(api sdk.API) error {
	api.Menu("Отчёты", "/")                       // пункт меню → GET /{$}
	api.Handle("GET /{$}", func(w http.ResponseWriter, r *http.Request) {
		api.Page(w, r, "Отчёты", template.HTML(body)) // обёртка админки: меню, шапка, подвал
	})
	api.Handle("POST /run", run)                  // шаблон — как у http.ServeMux
	return nil
}
```

- `api.Handle(pattern, h)` — маршруты под `/admin/x/<плагин>/…`, открыты только
  вошедшему в админку; `r.PathValue("id")` для `{id}`.
- `api.Path("/new")` → `/admin/x/studio.promo/new` — для `action` форм и ссылок.
  Не склеивайте адрес руками.
- `api.Menu(label, href)` — пункт меню (`href` от `/`, ведёт на `GET /{$}`).
- `api.Page(w, r, title, body template.HTML)` — отрисовка в обёртке админки.
  Разметку собирайте `html/template` из **строки в коде** (файлов и `embed`
  нет); пользовательские данные экранируются шаблоном или
  `template.HTMLEscapeString`. Тело запроса админки — до 1 МиБ.
- Изменяющие действия — `POST` + `http.Redirect(w, r, api.Path("/"), http.StatusSeeOther)`
  (post/redirect/get). Опасные — кнопка с `data-confirm="Удалить?"`.
- Форму с файлом читайте потоково: `r.MultipartReader()` → `NextPart` →
  `io.LimitReader(part, предел)`. `ParseMultipartForm`, `FormFile` нет;
  `FormValue` читает только строку запроса и urlencoded-форму.

## Строгий CSP: разметка без скриптов и стилей

Страницы плагина отдаются с политикой `script-src 'self'; style-src 'self';
img-src 'self' data:; connect-src 'self'` — исключений нет. Поэтому в разметке:

- **нет** `<script>` (ни встроенного, ни `src`), **нет** `onclick=`/`onsubmit=` и
  других обработчиков, **нет** `style="…"` и `<style>`. Скрипт плагина в админке
  не исполняется вообще — всё делайте серверной разметкой, формами и ссылками;
- оформление — классами админки: `card` (+ `p-5 sm:p-6`), `btn`, `btn-ghost`,
  `btn-danger`, `field`, `label`, `input`, `data-table` (внутри `td-strong`,
  `td-num`), `notice` (+ `is-error`), `text-muted`, `font-mono`, `overflow-x-auto`
  и утилитные классы вида `mt-4`, `grid`, `gap-4`, `sm:grid-cols-…`. Новых
  имён не выдумывайте: произвольной утилиты Tailwind может не оказаться в
  собранном CSS админки;
- картинки — со своего магазина или `data:`; запросы из браузера — только на
  свой магазин. Векторные картинки (SVG) не отдаются — используйте PNG;
- доступны без скрипта только два атрибута: `data-confirm="Вопрос?"` на кнопке и
  `data-href="/admin/x/…"` на `<tr>` (кликабельная строка).

Самодостаточный каркас страницы с формой и таблицей:

```go
body := `<div class="card p-5 sm:p-6">
  <div class="notice is-error">Ключ API не задан — заполните настройки.</div>
  <form method="post" action="` + api.Path("/run") + `" class="mt-4 grid gap-4">
    <div class="field"><label class="label" for="from">С даты</label>
      <input class="input" id="from" name="from" type="date" value="` +
	template.HTMLEscapeString(from) + `"></div>
    <button class="btn" type="submit">Сформировать</button>
  </form>
  <div class="overflow-x-auto mt-4"><table class="data-table">
    <tr><th>Заказ</th><th>Статус</th><th class="td-num">Сумма</th></tr>
    <tr data-href="` + api.Path("/order/1") + `">
      <td class="td-strong">№ 1</td><td>оплачен</td>
      <td class="td-num">` + api.Money(123456) + `</td></tr>
  </table></div>
</div>`
api.Page(w, r, "Отчёты", template.HTML(body))
```

Ответы плагина (`Handle`): тип — `text/html` (страницы — через `api.Page`),
`application/json`, `text/plain`, `text/csv`, `application/pdf`, `image/png`,
`image/jpeg`, `image/gif`, `image/webp`; прочий `Content-Type` (JS, SVG, XML,
`application/octet-stream`) ядро заменяет на 500. Для выгрузки в Excel —
`text/csv` с `Content-Disposition: attachment; filename="…"` и BOM. Заголовки
безопасности ядро ставит сам, куки `flycms_…` и `cart` не ставятся.

## Страница настроек плагина

Общие настройки (ключ сервиса, адрес для отчётов, переключатели) объявляйте в
`Init` **один раз**; владелец заполняет их на странице плагина в «Плагинах»:

```go
api.RegisterSettings([]sdk.Field{
	{Key: "api_key", Label: "Ключ API", Kind: "password", Required: true},
	{Key: "report_to", Label: "Почта для отчёта", Hint: "Куда слать отчёт"},
	{Key: "mode", Label: "Режим", Kind: "select", Options: []string{"тест", "боевой"}},
})
```

- Поля — `sdk.Field`: `Key` `[a-z][a-z0-9_]{0,31}`, `Label`, `Hint`, `Kind`
  (`""`, `number`, `textarea`, `select` с `Options`, `password`), `Required`.
  Секрет в форму не выводится, пустое поле его не меняет. Неверное поле или
  второй вызов — плагин не загружается.
- `api.Setting(ctx, key)` — читает значение из базы **сейчас** (до 5 с), без
  «Перечитать». Пустая строка без ошибки — не заполнено. **Ошибка** — ключ не
  объявлен или база не ответила: остановите то, что от настройки зависит, а не
  считайте её пустой (иначе сбой базы снимет ограничение владельца).
- Значения лежат в настройках магазина: `api.DB()` их не видит. Незаполненное
  `Required` — только предупреждение; что делать без настройки, решает плагин.

## Журнал и письма

- `api.Log(msg)` — строка для владельца на странице плагина (последние 100,
  свежие сверху, до перезапуска) и в журнале службы. До 1000 знаков, не чаще
  60 в минуту. **Секреты, пароли, номера карт — не пишите.**
- `api.Mail(ctx, to, subject, html) error` — через почту магазина (SMTP из его
  настроек, от его отправителя). С v0.6.0 требует группу **`mail:send`** в
  `plugin.json` (`"access": ["mail:send"]`) и согласия владельца (одобряется
  при установке из маркетплейса и переключается на странице плагина; при
  установке папкой изначально выключено). С включённым правом получатель —
  **любой один** корректный адрес (владелец, покупатель, поставщик, курьер),
  без имени, кавычек, угловых скобок, пробелов, запятых, управляющих символов,
  IP-литералов и с точкой в домене. Адрес владельца плагину по-прежнему не
  виден — спросите его в `RegisterSettings`. Тема — одна строка до 200 знаков,
  тело — HTML до 256 КиБ, вёрстка ваша (экранируйте данные). До 100 писем в час
  на плагин (считая отказы, счётчик в базе магазина), весь вызов — до 10 с,
  требует действующей лицензии. Каждое письмо пишется в журнал плагина и
  службы. Ошибку (нет права, нет почты, лимит, SMTP) покажите владельцу на
  странице, в цикле не повторяйте. Демо-магазин писем не шлёт; плагин с
  `mail:send` на v0.5.0 не загрузится («неизвестное право»).

## Данные для отчёта

- Свои данные — `api.DB()` и таблицы, созданные в `Init`. Данные магазина —
  только чтение, `access` в `plugin.json`: `orders:read` (заказы, оплаты,
  отгрузки), `catalog:read`, `customers:read`. Права владелец может выключить:
  запрос вернёт ошибку «нет права «…» — включите его на странице плагина» —
  покажите её на странице, не падайте. Запросы — без транзакций, до 15 с.
- **Колонки представлений** (сверено с миграцией ядра `000020_base.up.sql`):
  - `plugin_orders` (`orders:read`): `id`, `customer_id`, `payer_type_id`,
    `payment_method_id`, `delivery_method_id` — `bigint` (`customer_id` и
    `*_method_id` бывают `NULL`); `customer`, `phone`, `email`, `currency_code`,
    `promo_code`, `note`, `status` — `text`; `subtotal`, `discount`,
    `delivery_total`, `total`, `paid_total` — `bigint`, копейки;
    `created_at`, `updated_at` — `timestamptz`.
  - `plugin_customers` (`customers:read`): `id` — `bigint`; `name`, `email`,
    `phone` — `text`; `blocked` — `boolean`; `created_at` — `timestamptz`.
  - В `api.DB()` строки — `map[string]any`: `bigint` → `int64`, `text` →
    `string`, `timestamptz` → `time.Time`, `boolean` → `bool`, `NULL` → `nil`.
  - `currency_code` заказа ядро всегда пишет `RUB` — расчётная валюта заказа
    одна, пересчитывать не нужно (в `sdk.Order` валютного поля поэтому нет).
    Представления только для чтения, пишет в них ядро. Например, отчёт по
    статусам:
    `select status, count(*), sum(total) from plugin_orders where created_at >= $1 and created_at < $2 group by status`.
- Деньги — копейки в `int64`; для показа — `api.Money(kopecks)`.
- Долгий отчёт — в фоновую горутину с `defer recover()` (`flycms-plugin`), а
  страница показывает готовое.

## Чек-лист

- [ ] Все POST — post/redirect/get; разметка без `<script>`, `on…=`, `style`.
- [ ] Данные пользователя экранированы; запросы с `$1`, без склейки SQL.
- [ ] Ошибки базы/прав/настроек показаны владельцу, а не паника или пустая страница.
- [ ] Секреты — `Kind: "password"`, в `Log` и HTML не попадают.
- [ ] Если есть `api.Mail`: в `plugin.json` объявлено `"mail:send"`, ошибки (право выключено, SMTP, лимит) показаны владельцу.
- [ ] Тексты интерфейса — по-русски.
- [ ] Загружается в магазине (`upload_plugin` через MCP тестового магазина или
      «Перечитать»), страница отвечает 200 (`plugin_request`
      `{"name":"<пространство.имя>","path":"/"}`, затем тот же вызов с `plan`)
      и открывается из меню; `plugin_errors` пуст.
- [ ] `flycms-check`.
