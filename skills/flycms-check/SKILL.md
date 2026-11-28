---
name: flycms-check
description: Проверить плагин для магазина на flycms перед установкой и публикацией в маркетплейсе (SDK v0.5.0) — белый список stdlib, группы доступа plugin.json, горутины с recover, CSP в разметке админки, SQL (параметры, схема плагина), секреты, плоский архив .tar.gz до 1 МБ, тесты. Использовать после написания или правки плагина, на ревью чужого плагина, «проверь плагин», «готов ли к модерации».
---

# flycms-check — проверка плагина перед сдачей

Проходите пункты по порядку, на каждый находите конкретное место в коде
(файл:строка) или пишите «не применимо». Результат — список: `OK` / `НАЙДЕНО`
(с исправлением) / `НЕ ПРОВЕРЕНО` (если нужна загрузка в магазин, а его нет).
Не объявляйте плагин годным, пока не выполнена загрузка в магазин (п. 9):
`go build` не видит запретов песочницы.

Эталоны — `sdk.go`, `README.md` этого репозитория, `sdk/example/`.

## 1. Структура и манифест

- [ ] Папка называется `<пространство>.<имя>`, пакет внутри — коротким именем
      (`package promo`); есть `func Init(api sdk.API) error`.
- [ ] `plugin.json` — объект JSON: `name` равен имени папки, `title`,
      `description`, `version` (semver), `access` — только известные группы без
      повторов: `catalog:read`, `orders:read`, `customers:read`,
      `catalog:write`. `postgres` — число, если SQL требует новый Postgres.
- [ ] **Группы минимальны**: каждая объявленная реально нужна (`OnOrder` →
      `orders:read`, `Catalog()` → `catalog:write`, SQL-чтение каталога →
      `catalog:read`, покупатели → `customers:read`), и каждая нужная
      объявлена. Лишняя группа — повод вернуть плагин.
- [ ] `README.md`: что делает, что без ключа (платный), внешние сервисы и зачем,
      **минимальная версия магазина**.
- [ ] Только `*.go` (без `_test.go`), `plugin.json`, `README.md`; подпапок нет.

## 2. Песочница: импорты и имена

Разрешены `github.com/orgflycms/sdk` и пакеты списка:

```text
archive/zip bufio bytes cmp compress/flate compress/gzip compress/zlib
container/heap container/list container/ring context crypto crypto/aes
crypto/cipher crypto/ecdh crypto/ecdsa crypto/ed25519 crypto/elliptic
crypto/hmac crypto/md5 crypto/rand crypto/rsa crypto/sha1 crypto/sha256
crypto/sha512 crypto/subtle crypto/tls crypto/x509 crypto/x509/pkix
encoding encoding/asn1 encoding/base32 encoding/base64 encoding/binary
encoding/csv encoding/hex encoding/json encoding/pem encoding/xml errors fmt
hash hash/adler32 hash/crc32 hash/crc64 hash/fnv hash/maphash html
html/template image image/color image/draw image/jpeg image/png io math
math/big math/bits math/cmplx math/rand/v2 mime mime/multipart
mime/quotedprintable net/http net/mail net/netip net/textproto net/url path
regexp slices sort strconv strings sync sync/atomic text/tabwriter
text/template time unicode unicode/utf16 unicode/utf8
```

Список сверяйте с «Что доступно плагину» в `README.md` — он первичен. Импорт
чужого пакета — ошибка загрузки; имя вне проверенных — тоже.

- [ ] Нет `os`, `os/exec`, `syscall`, `io/fs`, `io/ioutil`, `path/filepath`,
      `embed`, `archive/tar`, `database/sql`, `net` и `net/smtp`, `net/http/*`
      (`httptest`, `httputil`, `cookiejar`), `log`, `log/slog`, `reflect`,
      `unsafe`, `runtime`, `plugin`, `go/*`, `testing`, `maps`, `iter`,
      `math/rand`, `encoding/gob`, `image/gif`.
- [ ] Нет серверной стороны `net/http` (`ListenAndServe`, `ServeMux`,
      `FileServer`, `DefaultClient`, `DefaultTransport`, `Transport.Proxy`,
      `DialContext`); адреса — только `api.Handle`/`HandlePublic`.
- [ ] `slices`: только `Contains`, `Index`, `Equal`, `Clone` (+ `cmp.Compare`,
      `cmp.Less`); `slices.Sort/SortFunc/Max/Insert`, `cmp.Or` нет — `sort`.
- [ ] Нет функций Go 1.23+ (интерпретатор знает Go 1.22).
- [ ] Нет `fmt.Print*` как «логирования» (пишет в никуда) — `api.Log`.
- [ ] Нет присваивания нескольким полям структуры одним оператором
      (`e.A, e.B = x, y`) — Yaegi может молча оставить поле прежним.
- [ ] `recover()` печатается через `fmt.Sprint(r)`, нет `r.(string)`/`r.(error)`.
- [ ] Литералы sdk — с именами полей (`sdk.Field{Key: …}`), не позиционные.

Быстрая проверка импортов (подставьте путь к папке плагина):

```sh
rg -n '^\s*(\w+ )?"[^"]+"$|^import "' --glob '*.go' studio.promo/
```

## 3. Горутины и фатальные ошибки

- [ ] Каждый `go …` и каждая функция в `time.AfterFunc`/`context.AfterFunc`
      начинается с `defer func(){ if r := recover(); r != nil { … } }()`.
      Особенно `go worker(x)` и `go c.loop()` — ядро их **не** подстрахует.
      Поиск: `rg -n '\bgo \w|AfterFunc|\.Go\(' --glob '*.go' <папка>`.
- [ ] Фоновый цикл — литерал `go func(){…}()` со `time.Sleep` между проходами и
      обращением к сети/базе (иначе после «Перечитать» живёт вторая копия).
- [ ] Общие `map` защищены `sync.Mutex`/`RWMutex` (одновременная запись —
      фатальная ошибка, не паника); нет `Unlock` незапертого мьютекса;
      нет бесконечной рекурсии.
- [ ] Состояние пакета, которое читают обработчики оплаты/доставки (они
      зовутся параллельно), — под мьютексом.

## 4. Разметка и CSP (страницы админки)

- [ ] В строках, уходящих в `api.Page`, нет `<script>`, `onclick=`/`on…=`,
      `style="…"`, `<style>`, `javascript:` в ссылках. Оформление — классами
      админки (`card`, `btn`, `input`, `field`, `label`, `data-table`, `notice`).
- [ ] Картинки — своего магазина или `data:`; внешних скриптов, шрифтов и
      `fetch` на чужие домены нет.
- [ ] Данные пользователя в разметке экранированы (`html/template` или
      `template.HTMLEscapeString`); `template.HTML(…)` применяется только к
      собранной и проверенной разметке.
- [ ] Типы ответов — из списка (`text/html`, JSON, text/plain, CSV, PDF, png/
      jpeg/gif/webp); открытые адреса — не HTML/JS/SVG.
- [ ] Изменяющие действия — POST, не GET.

Поиск: `rg -n '<script|onclick|onsubmit|onchange|style=|<style|javascript:' --glob '*.go' <папка>`.

## 5. SQL и данные

- [ ] Все запросы параметризованы (`$1`, `$2`), без склейки строк из ввода;
      динамические имена колонок — только из белого списка в коде.
      Поиск: `rg -n 'Query\(|Exec\(' --glob '*.go' <папка>`.
- [ ] Свои таблицы создаются в `Init` (`create table if not exists`), без
      префикса; запись в таблицы магазина через SQL не делается (её нет) —
      каталог меняется только `api.Catalog()`.
- [ ] Читаются только таблицы из объявленных групп; не рассчитывают на
      `settings`, `users`, `customers` (есть `plugin_customers`), `orders` (есть
      `plugin_orders`), `carts`, `payment_method_settings`.
- [ ] Ошибки базы/прав («нет права …») показываются владельцу, а не
      игнорируются и не паникуют; нет транзакций (`BEGIN`) — их нет в `sdk.DB`.
- [ ] Представления/ограничения на таблицы магазина заново создаются в `Init`
      (`create or replace view …`).

## 6. Деньги, время, ввод

- [ ] Деньги — `int64` копейки; нет `float64` для сумм; показ — `api.Money`.
- [ ] Ввод на открытых адресах: проверка вызывающего (пароль, подпись,
      `ConstantTimeCompare`); тело ограничено; `ctx.Done()` в длинных циклах.
- [ ] Подпись `Notify` оплаты проверяется; `Amount` — в копейках.
- [ ] Исходящие запросы: `Timeout`/`ctx`, не `http.DefaultClient`, не
      `InsecureSkipVerify` (если нужен чужой корень — `x509.NewCertPool`).

## 7. Секреты и приватность

- [ ] Ключи/пароли — `Field{Kind: "password"}`, не в коде, не в `api.Log`, не
      в HTML, не в исходящих запросах к чужим сервисам без необходимости.
- [ ] Нет обфускации и загрузки кода извне (`eval`-подобного); модератор читает
      код. Платный плагин: проверка `api.License()` на **каждом** запросе, не
      только в `Init`; README говорит, что работает без ключа.

## 8. Упаковка

```sh
cd studio.promo
tar -czf ../studio.promo-1.0.0.tar.gz *.go plugin.json README.md
tar -tzf ../studio.promo-1.0.0.tar.gz
ls -l ../studio.promo-1.0.0.tar.gz
```

- [ ] В списке только файлы: `*.go`, `plugin.json`, `README.md`; без каталогов,
      `./`-подпапок и `_test.go`.
- [ ] Размер **не более 1 МБ**.
- [ ] Имя пакета = короткое имя; в архиве есть `func Init(`.
- [ ] `version` в `plugin.json` = версия заявки и больше предыдущей опубликованной.
- [ ] Картинки для карточки — jpeg/png/webp до 2 МБ, не более пяти.

## 9. Загрузка и тесты

- [ ] `go build ./...` в корне sdk (с папкой плагина рядом с `example/`) — без
      ошибок.
- [ ] Логика без магазина покрыта обычными тестами `go test` — **вне архива**.
- [ ] **Загрузка в магазин**: папка в `/opt/flycms/plugins/`, «Перечитать» —
      ошибок нет в разделе «Плагины»; раздел открывается; сценарий пройден
      руками (в том числе с выключенным правом — ошибка видна, магазин жив).
- [ ] Права на странице плагина совпадают с `access`.

## Отчёт

Выдайте: `Плагин`, `Версия`, `Проверено/Не проверено`, список `НАЙДЕНО` с
`файл:строка` и исправлением, блокирующие замечания (отдельно) и итог: «готов к
установке» / «готов к модерации» / «вернуть на доработку». Если магазина для
загрузки нет — итог не выше «готов к ручной загрузке» с пометкой «п. 9 не
выполнен».
