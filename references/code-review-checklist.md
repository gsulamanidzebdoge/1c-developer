# Code Review Checklist (Ревью существующего кода)

Use this when the user asks you to **review, audit, or critique existing 1C code** (a module, a query, a posting handler, a PR-style diff) rather than write new code. Reviewing is a distinct mode from building: you start from someone else's code, find what is wrong or risky, and report it constructively. All findings are written in fluent Georgian; quote the relevant code and propose a concrete fix.

## Review workflow

1. **Understand intent first.** Restate, in Georgian, what the code is meant to do and in what context it runs (module type, client/server, called from where, data volumes). If intent is unclear and it changes your judgment, ask one focused question.
2. **Pass through the dimensions below**, top to bottom — correctness first, then concurrency, performance, standards, security, localization, maintainability. Read the relevant reference file when a dimension needs depth.
3. **Report findings grouped by severity** (see format). For each: what, why it matters, and a concrete corrected snippet.
4. **Acknowledge what's done well** briefly — review is not only fault-finding, and it helps the user trust the critique.

## Severity levels

- 🔴 **კრიტიკული (Critical)** — data corruption, wrong results, security hole, or a multi-user race. Must fix before shipping.
- 🟠 **მნიშვნელოვანი (Major)** — real performance problem, missing error handling, standards violation that will bite later.
- 🟡 **მცირე (Minor)** — readability, naming, small inefficiency, missing comment.
- 🟢 **რეკომენდაცია (Suggestion)** — optional improvement, alternative approach.

## Review dimensions

### 1. Correctness & business logic
- Does the code actually implement the stated rule? Off-by-one, wrong sign on register movements (Приход/Расход), wrong comparison operator?
- Are empty/`NULL`/`Неопределено` results handled? Is `ЗначениеЗаполнено` checked before use?
- Marked-for-deletion or non-posted references treated correctly?
- Date boundaries (begin/end of period, `КонецДня`, exclusive `.Остатки(&Дата)` vs `Граница(..., ВидГраницы.Включая)`) correct?
- Write/delete handlers (`ПередЗаписью`, `ПриЗаписи`, event subscriptions) check `ОбменДанными.Загрузка` so data-exchange imports aren't disrupted?

### 2. Client/server architecture
- Is there **any database access on the client** (`&НаКлиенте`)? That is always wrong — flag it.
- Is `&НаСервереБезКонтекста` used where form context isn't needed (cheaper), instead of `&НаСервере`?
- Are there server round-trips **inside a loop**? Batch them into one call.
- Is whole-object data shuttled across the client/server boundary when a few values would do?
- Server-call parameters not declared `Знач`, while form data (`Объект.Товары`) is passed → «Нельзя изменять поле, содержащее объект данных формы» at run time (🔴).
- `ТаблицаЗначений` / `ДеревоЗначений` returned to the client → «Отсутствует отображение для типа ValueTable» on the thin and web client (🔴). Return an array of structures.

### 3. Concurrency, transactions, posting
- Read-then-write on balances **without a managed lock** → race condition (🔴). See `locking-transactions-posting.md`.
- Every `НачатьТранзакцию` paired with commit/rollback on all paths? Rollback in the exception handler?
- Locks acquired in a consistent order (deadlock risk)? Lock scope narrowed to the dimensions touched?
- Lock space named after a virtual table (`"РегистрНакопления.Х.Остатки"`) instead of the register (`"РегистрНакопления.Х"`) → «Неверное имя пространства блокировок» on every run (🔴).
- Balance checked *after* `Движения.Х.Записать()` by comparing required > balance → the document's own quantity is subtracted twice and valid postings are refused (🔴). After the write, check for a negative balance.
- `НачатьТранзакцию()` inside `Попытка` instead of immediately before it?
- Posting (`ОбработкаПроведения`): movements formed set-based and idempotently? Balance control matches the chosen proactive/retrospective strategy?
- Slow/external/interactive work inside a transaction → flag it.

### 4. Queries & performance
- **Query inside a loop** (запрос в цикле) → the number-one issue (🔴/🟠). Rewrite set-based. See `query-language-and-optimization.md`.
- Balances/turnovers recomputed from documents instead of virtual tables?
- Filters in the outer `ГДЕ` that belong in virtual-table parameters?
- Direct join with a virtual table (`JoinWithVirtualTable`) or subquery inside `СОЕДИНЕНИЕ`, instead of staging in an indexed temp table?
- Right-table filter in `ГДЕ` silently turning a `ЛЕВОЕ СОЕДИНЕНИЕ` into an inner join?
- `ПОДОБНО '%...'` with a leading wildcard; functions or `ИЛИ` across indexed fields in `ГДЕ`/`ПО`; `ОБЪЕДИНИТЬ` where `ОБЪЕДИНИТЬ ВСЕ` suffices; selecting unneeded columns?
- Heavy dynamic-list queries degrading list forms, or custom dynamic-list query missing `ОсновнаяТаблица`?

### 5. Standards & maintainability
- Is the code unnecessarily complex, deeply nested, or over-engineered? Priority #1 is human readability and easy modification — flag tangled control flow or needless abstractions that can be written simply and flatly (🟠/🟡).
- Module organized with `#Область` regions in standard order?
- Hardcoded magic values (statuses, codes, GUIDs) instead of Перечисления / предопределённые элементы / Константы?
- `Выполнить()` / `Вычислить()` on dynamic strings (static-analysis, performance, and injection risk)?
- Procedures single-purpose and reasonably short? Names meaningful?
- Exported procedures/functions carry formal Russian documenting comments (`Параметры:`, `Возвращаемое значение:`) with no leftover temporary `// [შენიშვნა]` notes in production code?
- Platform/БСП method re-implemented by hand instead of reused?

### 6. Error handling & logging
- Risky operations wrapped in `Попытка ... Исключение`? No **empty** `Исключение` block silently swallowing failures (🔴/🟠)?
- Technical detail logged via `ЗаписьЖурналаРегистрации` with `ПодробноеПредставлениеОшибки`, and a clean message shown to the user?

### 7. Security & access
- Query text built by concatenating user/external input instead of `УстановитьПараметр`? → injection (🔴).
- Unjustified privileged mode bypassing RLS?
- `РАЗРЕШЕННЫЕ` used appropriately when RLS is in play?
- Secrets/tokens hardcoded instead of the БСП safe storage (`ОбщегоНазначения.ЗаписатьДанныеВБезопасноеХранилище`)?
- External JSON read with `ПрочитатьJSON(Чтение)` into `Структура`, so a key like `order-id` crashes the import? Pass `Истина` for `Соответствие`.
- Outbound/inbound JSON written with `УстановитьТелоИзСтроки(Строка)` without `КодировкаТекста.UTF8, ИспользованиеByteOrderMark.НеИспользовать` (UTF-8 BOM breaking strict external REST parsers)?

### 8. Localization & UX
- User-facing strings hardcoded instead of `НСтр(...)` with a `ka` variant? A string without a `ka` variant is shown to a Georgian-language user as an empty string.
- Event-log event names built with `НСтр` but without the main-language code as the second argument (one event split into several names)?
- Modal/synchronous dialogs (`Предупреждение`, `Вопрос`) in code meant for the web client, instead of the async `ПоказатьПредупреждение`/`ПоказатьВопрос` or `Асинх/Ждать` model? See `development-standards.md`.

### 9. Extensions (if reviewing an extension)
- `&ИзменениеИКонтроль` used anywhere? Flag it and recommend `&Перед`/`&После`, `&Вместо`, or another clean alternative instead (🟠).
- `&Вместо` used where `&После`/`&Перед` would suffice, or missing `ПродолжитьВызов(...)` / delegation to an own common module?
- Business logic stuffed into a borrowed module instead of the extension's own module?
- See `configuration-extensions.md`.

### 10. СКД & print forms (if reviewing a report or print form)
- Missing balance roles (`НачальныйОстаток` / `КонечныйОстаток` + `Период`) on `ОстаткиИОбороты` in СКД → balances silently double-sum across periods (🔴)?
- Hard-coded `ГДЕ` instead of `{ГДЕ ...}`, or `&КонецПериода` truncated at `00:00:00`?
- Querying per document inside a `Печать()` loop over `МассивОбъектов`, or missing `УправлениеПечатью.ЗадатьОбластьПечатиДокумента`?
- External processor/report setting `БезопасныйРежим = Ложь` without a genuine external-resource requirement?
- See `reports-skd-and-print-forms.md`.

## Reporting format

Structure the review in Georgian like this:

```
## შეფასების შეჯამება
<2–3 წინადადება: საერთო მდგომარეობა, მთავარი რისკი>

## კრიტიკული საკითხები 🔴
1. <პრობლემა> — <რატომ არის საშიში>
   <კოდის ციტატა>
   შესწორება: <გასწორებული ფრაგმენტი>

## მნიშვნელოვანი 🟠
...

## მცირე / რეკომენდაციები 🟡🟢
...

## რა არის კარგად გაკეთებული ✅
...
```

Keep it specific to the reviewed code — quote the actual lines, give the actual fix, never generic advice. If the code is large, prioritize: lead with the few findings that matter most rather than an exhaustive flat list.
