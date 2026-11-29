# Скилы для ИИ-агентов

Шесть скилов в формате [Agent Skills](https://agentskills.io) (`SKILL.md` с
полями `name` и `description`) ведут ИИ-агента — Claude Code, Codex, Cursor,
Gemini CLI, Antigravity и другие, которые умеют скилы, — по правилам SDK:
каркас плагина, права к базе, песочница, оплата, доставка, импорт каталога,
страницы в админке и проверка перед установкой. Версия скилов идёт вместе с
контрактом: сейчас они описывают **SDK v0.6.0** и ничего сверх `sdk.go`.

## Какой скил когда

| Скил | Когда использовать |
|---|---|
| [`flycms-plugin`](flycms-plugin/SKILL.md) | Любая доработка магазина плагином: имя, каркас по `example/`, `plugin.json` и группы доступа (включая `mail:send`), песочница, `defer recover()` в горутинах, упаковка `.tar.gz`, проверка. Начните с него |
| [`flycms-integration`](flycms-integration/SKILL.md) | Связь с внешней системой — CRM, 1С, склад, мессенджер: `OnOrder`, `SetShipment`, открытые адреса `/x/<плагин>/`, `Catalog()`, исходящие запросы и TLS (корень Минцифры встроен в ядро с v0.6.0) |
| [`flycms-checkout`](flycms-checkout/SKILL.md) | Свой способ оплаты (`RegisterPayment`: `Start`, `Notify`, `Check`, `Validate`), счёт PDF (`api.PDF`), доставка (`RegisterDelivery`, `NewBuyerError`, `SetShipment`), скидки в корзине (`OnCart`) |
| [`flycms-import`](flycms-import/SKILL.md) | Перенос и обновление каталога: файл для «Импорт CSV» (формат, ключи, деньги, типы цен, остатки, картинки) или плагин с `api.Catalog()` |
| [`flycms-admin`](flycms-admin/SKILL.md) | Своя страница или отчёт в админке: `Menu`/`Handle`/`Page`, строгий CSP без скриптов и стилей, `RegisterSettings`/`Setting`, `Log`, `Mail` (с правом `mail:send`) |
| [`flycms-check`](flycms-check/SKILL.md) | Проверка плагина перед установкой и публикацией: белый список stdlib, права (включая `mail:send`), горутины, CSP, SQL, секреты, архив ≤ 1 МБ |

Скилы ссылаются друг на друга: задача «выгружать заказы в CRM» — `flycms-plugin`
→ `flycms-integration` → `flycms-check`.

## Установка вручную

Скил — папка с `SKILL.md`; ставится копированием папок `flycms-*` в каталог
скилов вашего ассистента:

```sh
git clone https://github.com/orgflycms/sdk.git
cd sdk
```

| Ассистент | Для проекта | Для всех проектов |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.codex/skills/` |
| Gemini CLI, Antigravity | `.agents/skills/` | `~/.gemini/skills/` |
| Cursor и другие, понимающие `.agents` | `.agents/skills/` | — |

Пример для Claude Code в проекте магазина (папка скила должна лежать внутри
каталога скилов целиком, `SKILL.md` — в её корне):

```sh
mkdir -p .claude/skills
cp -r sdk/skills/flycms-plugin sdk/skills/flycms-integration sdk/skills/flycms-checkout \
      sdk/skills/flycms-import sdk/skills/flycms-admin sdk/skills/flycms-check .claude/skills/
```

Перезапустите ассистента или обновите список скилов — скилы подхватятся по
`description`: достаточно описать задачу словами («сделай плагин, который
выгружает оплаченные заказы в CRM»). Пути каталогов зависят от версии
ассистента — сверьтесь с его документацией, если скилы не появились.

## Установка одним промптом

Скопируйте текст ниже и отправьте своему ассистенту (Claude Code, Codex,
Cursor, Antigravity) в проекте магазина — он поставит скилы сам:

```text
Установи скилы flycms для ИИ-агентов.

1. Скачай репозиторий https://github.com/orgflycms/sdk (git clone --depth 1 в новую временную папку; если git недоступен — скачай архив ветки main и распакуй в новую папку). Ничего в нём не запускай, только читай.
2. В репозитории есть папка skills/ с шестью скилами: flycms-plugin, flycms-integration, flycms-checkout, flycms-import, flycms-admin, flycms-check. В каждой лежит SKILL.md.
3. Скопируй эти шесть папок целиком в каталог скилов, который читает ЭТОТ ассистент: Claude Code — .claude/skills/ в проекте (или ~/.claude/skills/); Codex — .agents/skills/ в проекте (или ~/.codex/skills/); Gemini CLI и Antigravity — .agents/skills/ в проекте (или ~/.gemini/skills/); Cursor — .agents/skills/ в проекте. Если такой папки нет — создай. Если скил с таким именем уже есть — не перезаписывай молча, покажи отличия и спроси.
4. Ничего не удаляй и не переименовывай. Папку со скачанным репозиторием не трогай.
5. Проверь, что у каждой скопированной папки есть SKILL.md с полями name и description, и покажи список установленных скилов и путь, куда они поставлены.
6. Скилы описывают плагины flycms по SDK v0.6.0; контракт — sdk.go в том же репозитории. Если чего-то нет в sdk.go, этого нет — не придумывай методов.
Когда закончишь, напиши: «Скилы flycms установлены» и перечисли их.
```

Промпт на сайте — тот же: <https://flycms.ru/docs#skills>.

## Обновление

Скилы выходят вместе с `sdk`: новая версия контракта — новый `git pull`
(или `git clone`) и повторная копия папок `flycms-*`. Версия SDK, под которую
написаны скилы, указана в `description` каждого `SKILL.md`.

## Лицензия

MIT, как и весь репозиторий — файл [LICENSE](../LICENSE).
