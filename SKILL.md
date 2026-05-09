---
name: notion-transcript-bridge
description: Use when the user wants to set up Notion as a destination for transcripts (from voice messages, meetings, audio recordings, or any source) via Claude Code. Triggers — "set up Notion for transcripts", "connect Notion to Claude", "configure Notion MCP", "налаштуй Notion для транскриптів", "підключи Notion для транскрибації", "як інтегрувати Notion з Claude Code", "Notion bridge", "транскрипти в Notion".
---

# Notion Transcript Bridge

Setup-скіл для підключення Notion як destination'а транскриптів через Claude Code MCP.

Цей скіл **НЕ** транскрибує і **НЕ** записує звук. Він тільки прокладає міст: будь-який текст транскрипту → Claude Code → Notion (як сторінка або запис у базі).

---

## Перш ніж робити — спитай у користувача

**Не вгадуй структуру даних. Не пропонуй "рекомендовані поля бази".** Питання за питанням, дочекайся відповіді, тоді рухайся:

1. **Notion workspace** — є існуючий чи треба створити? Який план (Free / Plus / Business)?
2. **Джерело транскриптів** — звідки текст береться? (Telegram голосові / Zoom / mic / готові .txt файли / щось інше)
3. **Куди в Notion** — у існуючу базу/сторінку, чи створити нову? Якщо існуюча — попроси скинути URL.
4. **Структура запису** — які поля користувач хоче бачити в кожному записі? (Не пропонуй — нехай скаже сам або скаже "придумай мінімум")
5. **Live чи batch** — треба читати транскрипт у real-time під час зустрічі (live daemon) чи достатньо batch-режиму (файли вже готові, заливаємо)?
6. **Тригер** — як запускається? Користувач сам пише в чат "залий цей транскрипт", чи має бути автоматизація (cron, hook, watch-folder)?
7. **Мова та приватність** — чи є чутливі дані в транскриптах? (від цього залежить рішення про cloud vs local whisper, public vs internal database)

Якщо користувач не знає — запропонуй мінімальний MVP-варіант (тільки Notion MCP + ручний промпт у Claude) і скажи що решту можна нашарувати потім.

---

## Як це працює (workflow)

```
[Транскрипт як текст]
       │
       ▼
[Claude Code session]
       │ (через MCP-інструмент notion-create-pages / notion-update-page)
       ▼
[Notion API] ──── Bearer Token (Internal Integration)
       │
       ▼
[Сторінка / запис у базі] ── видима в Notion UI юзера
```

**Ключове**: Claude НЕ бачить нічого в Notion за замовчуванням. Тільки ті сторінки/бази, які користувач **явно поділив** з інтеграцією. Це дизайн Notion — і це найчастіша причина "у мене не працює" (див. Pitfalls).

Опційний live-режим:

```
[Notion AI Meeting Note сторінка] ──HTTP poll──> [Playwright daemon] ──> [локальний JSON]
       │ (live транскрипт під час Zoom)             ↑ кожні 30с                │
       │                                                                       ▼
       │                                                              [Claude читає JSON]
       └─────────────── DOM scrape з Chrome cookies ──────────────────────────┘
```

Live-режим потрібен лише коли треба реагувати на транскрипт під час зустрічі. Для більшості випадків — batch достатньо.

---

## Кроки інсталяції

### Крок 1. Notion Internal Integration

Юзер сам:

1. Відкриває https://www.notion.so/my-integrations → **+ New integration**
2. **Type**: Internal (НЕ Public)
3. **Capabilities** — увімкнути:
   - Read content
   - Update content
   - Insert content
   - Read user information (опційно — для @mentions)
4. **Save** → копіює **Internal Integration Secret** (`ntn_…` або `secret_…`)

> Token показується раз. Регенерувати можна, але старий миттєво інвалідується.

### Крок 2. Поділитися сторінками з інтеграцією [КРИТИЧНО]

Юзер на тій сторінці/базі куди буде заливати транскрипти:

1. **`...`** у правому верхньому куті
2. **Connections** → **Add connection**
3. Вибрати свою інтеграцію → **Confirm**

Якщо користувач хоче дати доступ до всього workspace — то ж саме, але на root-сторінці workspace, з підтвердженням "Add to all subpages".

> **Це найчастіша причина факапу.** Якщо інтеграція створена і токен валідний, але Claude каже "object not found" — не поділилися сторінкою. Перевір список доступних сторінок: my-integrations → твоя інтеграція → tab **Access**.

### Крок 3. Підключити Notion MCP до Claude Code

У `~/.claude/settings.json` додати:

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "OPENAPI_MCP_HEADERS": "{\"Authorization\":\"Bearer ВСТАВ_ТОКЕН\",\"Notion-Version\":\"2022-06-28\"}"
      }
    }
  }
}
```

Зауваги:

- `OPENAPI_MCP_HEADERS` — JSON-рядок з екранованими лапками
- Заміни `ВСТАВ_ТОКЕН` на токен з Кроку 1
- `Notion-Version: 2022-06-28` стабільно працює (не оновлювати без потреби — нові версії API можуть зламати MCP)
- Якщо у юзера вже є інші MCP-сервери — додавай у блок `mcpServers`, не перезаписуй

### Крок 4. Перезапуск Claude Code

```bash
# вийти з поточної сесії
claude
```

### Крок 5. (Опційно) Live-режим

Тільки якщо юзер відповів "так" на питання 5 (live during meetings).

Передумови:

- macOS з Google Chrome
- Юзер залогінений у Notion в одному з Chrome-профілів
- Python 3.11+
- Залежності: `playwright` + `browser-cookie3` + `playwright install chromium`

Daemon-схема:

- Background-процес читає Chrome cookies → відкриває Notion-сторінку через Playwright headless → раз на N секунд робить DOM scrape транскрипту → пише в локальний JSON
- Claude під час сесії читає цей JSON

Готових daemon-скриптів у public домені нема — це треба написати під конкретний кейс юзера. Архітектурний референс: див. Pitfalls про DOM-fragility.

---

## Smoke tests (для перевірки що працює)

Після Кроку 4 у новій Claude-сесії:

```
1. "Знайди в моєму Notion сторінку <назва>" → має повернути результат
2. "Створи в Notion сторінку 'Test from Claude' у workspace root" → має створити (або сказати "не маю доступу до root", тоді в конкретній поділеній сторінці)
3. "Додай у сторінку <URL> блок з текстом 'hello'" → має додати
```

Якщо всі три проходять — bridge працює. Якщо ні — див. Troubleshooting.

---

## Pitfalls (типові факапи)

### 1. "Object not found" попри валідний токен

Сторінка не поділена з інтеграцією. **Це факап #1, перевіряй в першу чергу.**

### 2. Internal vs Public integration

Для свого workspace = тільки Internal. Public — для multi-tenant SaaS, якому користувачі віддають OAuth-доступ. Не плутати.

### 3. Capabilities виключені за замовчуванням

Після створення інтеграції всі capabilities стоять у "off". Read/Update/Insert треба ставити вручну (Крок 1.3).

### 4. Token витік

Якщо токен потрапив у git/Slack/чат — миттєво regenerate у my-integrations. Старий токен інвалідується одразу. **Не комітити settings.json у public repo.**

### 5. Notion-Version

`2022-06-28` працює стабільно. Не міняти "просто так". Notion API має breaking changes між версіями. MCP-server testing був на цій версії.

### 6. Rate limit

Notion API: 3 req/sec на інтеграцію. Для одного користувача через MCP — фактично невичерпано. Якщо daemon починає 429-итися — інтервал треба підняти.

### 7. Live daemon DOM-fragility

Notion періодично оновлює DOM сторінок AI Meeting Notes — селектори ламаються. Daemon треба писати з урахуванням: логуй raw HTML при failure'ах, переключай селектори без re-deploy. **Не використовувати daemon як єдине джерело даних — тільки як convenience layer над batch.**

### 8. Chrome cookie rotation

Notion обертає auth cookies. Daemon має перечитувати cookies з Chrome раз на 20-30 хв, інакше через ~годину почне отримувати 401.

### 9. Notion Markdown ≠ Notion Blocks

MCP create-pages приймає Markdown і конвертує в Notion blocks. Складні структури (toggles, callouts, embeds) можуть втратитись. Для критичних форматів — використовувати raw block API.

### 10. Великі транскрипти

Notion має ліміт на розмір блоку (2000 символів) і на кількість блоків в одній create-page (100). Якщо транскрипт довший — розбивай на чанки та aппенд через update-page.

---

## Troubleshooting

| Симптом                                                       | Що перевірити                                                                                            |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `claude doctor` показує помилку MCP                           | JSON у settings.json не валідний (лишня кома, неекрановані лапки)                                        |
| MCP завантажується, але інструменти `notion-*` не з'являються | Перезапустити Claude Code; перевірити `npx -y @notionhq/notion-mcp-server` руками — побачити stderr      |
| `unauthorized` при будь-якому запиті                          | Токен невалідний — regenerate і онови settings.json                                                      |
| `object_not_found`                                            | Сторінка/база не поділена з інтеграцією (Крок 2). Або юзер передає старий ID видаленої сторінки.         |
| `validation_error: page_id`                                   | Передається не той формат ID. Notion ID — 32-символьний hex з/без дефісів. URL з хвостом `?v=...` обріж. |
| Daemon 401 через годину                                       | Cookies постаріли — daemon має їх рефрешити з Chrome раз на 20-30 хв                                     |
| Daemon повертає порожній транскрипт                           | DOM селектори застаріли — Notion оновив сторінку. Лог raw HTML, онови селектори.                         |
| Notion створює сторінку, але форматування не те               | Markdown→blocks конверсія ламає складні елементи. Використовувати raw block API для критичних форматів.  |

---

## Команди-шпаргалки

```bash
# Перевірка MCP-сервера руками (поза Claude)
OPENAPI_MCP_HEADERS='{"Authorization":"Bearer ntn_...","Notion-Version":"2022-06-28"}' \
  npx -y @notionhq/notion-mcp-server

# Перевірка токена напряму через curl
curl -s https://api.notion.com/v1/users/me \
  -H "Authorization: Bearer ntn_..." \
  -H "Notion-Version: 2022-06-28" | jq

# Список всіх сторінок до яких має доступ інтеграція
curl -s -X POST https://api.notion.com/v1/search \
  -H "Authorization: Bearer ntn_..." \
  -H "Notion-Version: 2022-06-28" \
  -H "Content-Type: application/json" \
  -d '{}' | jq '.results | length'

# Notion doctor (чи валідний JSON у settings.json)
jq '.mcpServers.notion' ~/.claude/settings.json
```

---

## Що цей скіл навмисно НЕ робить

- Не пропонує структуру бази (поля, типи, теги) — це юзерське рішення, спитай у нього
- Не транскрибує сам — інструмент-агностик до джерела (whisper / OpenAI Whisper API / Telegram export / будь-що)
- Не пише live-daemon — це окремий проєкт, цей скіл лише дає архітектурний референс і pitfalls
- Не керує даними юзера — Claude через MCP працює тільки з тим, що юзер явно віддав

---

## Posle налаштування — як використовувати

Користувач у Claude-чаті:

> "Збережи в Notion цей транскрипт. URL бази/сторінки: <…>. Поля візьми з цієї сторінки, заповни розумно."

Claude через `notion-fetch` подивиться структуру → через `notion-create-pages` створить новий запис → поверне URL.

Якщо юзер хоче автоматизацію — додатково можна:

- Hook у Claude Code (`Stop` event) — після завершення транскрибації автоматично заливати
- Cron-задача (`schedule` skill) — раз на N хвилин перевіряти watch-folder і заливати нові .txt файли
- Telegram bot який сам викликає Claude API — окремий проєкт

Все це — окремі побудови над цим bridge, не частина його MVP.

---

_Скіл написано як setup-bridge, не як end-to-end продукт. Розширення під конкретний воркфлоу — задача наступної ітерації з юзером._
