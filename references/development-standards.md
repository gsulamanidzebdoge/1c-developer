# 1C Development Standards (Стандарты разработки 1С)

Reference for writing module code that conforms to the official 1C standards and the conventions of the Standard Subsystems Library (БСП / SSL). Code examples use Russian-syntax BSL by default; mirror English syntax if the user's codebase uses it.

## Contents
- Simplicity & human readability first (Priority #1)
- Module types and where logic belongs
- Compilation directives (client/server context)
- Common module flags
- Module structure and regions
- Naming conventions
- Variables, parameters, and explicitness
- Exception handling and logging
- Localizable strings with НСтр (including Georgian)
- Avoiding hardcoded values
- Asynchronous client model (Асинх/Ждать) and modal deprecation
- Reusing the platform and БСП
- Common БСП modules cheat sheet
- Development environment: Configurator vs 1C:EDT, platform version

## Simplicity & human readability first (Priority #1)

The single highest-priority rule for all code in this skill is **human readability and easy modification**. Avoid complex, clever, or over-engineered code whenever a simpler, clearer version does the job:

- **Flat, linear control flow.** Use early returns (`Если НЕ ... Тогда Возврат; КонецЕсли;` / `Продолжить;`) to eliminate deep `Если / ИначеЕсли` nesting pyramids.
- **Plain, direct logic over clever abstractions.** Do not introduce generic frameworks, dynamic reflection, or multi-layer wrappers for straightforward business logic. A developer opening the module six months later should understand what it does in seconds and be able to edit it safely.
- **Right-sized procedures.** Split genuinely distinct logical steps into well-named helper procedures, but do not shatter trivial 5-line code into a maze of indirection.
- **Readable queries and data structures.** Keep query batches and variable names self-explanatory. Introduce structural complexity (e.g., temp-table staging, batching, locks) only when correctness, concurrency, or performance genuinely demands it — and explain *why* in a brief `// [შენიშვნა]` note.

## Module types and where logic belongs

| Module | Purpose | Typical context |
|---|---|---|
| Модуль формы (Form module) | Form behavior, UI events | client + server directives |
| Модуль объекта (Object module) | Object logic: ОбработкаПроведения, ПередЗаписью, ОбработкаЗаполнения | server |
| Модуль менеджера (Manager module) | Object-type-level logic, shared helpers for that object | server |
| Общий модуль (Common module) | Reusable cross-object logic | flags decide context |
| Модуль сеанса (Session module) | Session parameters setup | server |

Put business logic in object/manager/common modules, not in form modules. Form modules should orchestrate UI and delegate real work to the server side. This keeps logic reusable and testable.

**Object write & validation lifecycle:**
- Validate required fields and line integrity in `ОбработкаПроверкиЗаполнения(Отказ, ПроверяемыеРеквизиты)` (not ad-hoc inside form buttons), attaching field-bound messages with `Сообщение = Новый СообщениеПользователю; Сообщение.Поле = "Объект.Склад";` (or БСП `ОбщегоНазначенияКлиентСервер.СообщитьПользователю`) so 1C highlights the exact UI control.
- Always guard `ПередЗаписью`, `ПриЗаписи`, `ПередУдалением` (and event subscriptions) with `Если ОбменДанными.Загрузка Тогда Возврат; КонецЕсли;` at the top so data-exchange imports don't trigger interactive checks or duplicate side effects.

**Managed form lifecycle & object conversion:**
- Standard order: `ПриСозданииНаСервере` (initial setup, dynamic list filters, conditional appearance) → `ПриОткрытии` (client) → `ПередЗаписью` (client) → `ПередЗаписьюНаСервере` → `ПриЗаписиНаСервере` → `ПослеЗаписиНаСервере` → `ПослеЗаписи` (client).
- Avoid calling `РеквизитФормыВЗначение("Объект")` / `ЗначениеВРеквизитФормы(...)` casually — it copies the entire object in memory and resets form-side state. Use it only when you genuinely need an object-module method on unsaved form data.

## Compilation directives (client/server context)

Every procedure/function in a form module must declare its execution context. Choosing the right one is both a correctness and a performance decision.

- `&НаКлиенте` (AtClient) — runs in the thin/web client. Handles user interaction. **No database access.** Use for event handlers like `ПриИзменении`, command handlers that then call the server.
- `&НаСервере` (AtServer) — runs on the server *with the full form context transferred both ways*. The most expensive call. Use only when you genuinely need to read/modify form attributes server-side.
- `&НаСервереБезКонтекста` (AtServerNoContext) — runs on the server **without** transferring form context. Much cheaper. **Prefer this** for any server work that can take its inputs as parameters and return results. Cannot touch `ЭтотОбъект`/form attributes directly.
- `&НаКлиентеНаСервереБезКонтекста` — compiled for both client and server-without-context; for small shared helpers (e.g., formatting) usable on either side.

Pattern: a client command handler does a quick UI check, calls a `&НаСервереБезКонтекста` function passing only the needed values, then updates the UI with the result.

```bsl
&НаКлиенте
Процедура РассчитатьИтог(Команда)
    Если НЕ ЗначениеЗаполнено(Объект.Контрагент) Тогда
        ПоказатьПредупреждение(, НСтр("ru = 'Заполните контрагента'; ka = 'შეავსეთ კონტრაგენტი'"));
        Возврат;
    КонецЕсли;
    Объект.СуммаИтог = РассчитатьИтогНаСервере(Объект.Контрагент, Объект.Дата);
КонецПроцедуры

&НаСервереБезКонтекста
Функция РассчитатьИтогНаСервере(Знач Контрагент, Знач Дата)
    // [შენიშვნა] სერვერული გამოთვლა კონტექსტის გადატანის გარეშე — იაფი გამოძახება
    Возврат РасчетыСервер.ИтогПоКонтрагенту(Контрагент, Дата);
КонецФункции
```

Two rules for anything that crosses the client/server boundary:
- **Declare server-call parameters `Знач`.** Parameters are passed by reference by default, and the platform copies them back to the client after the call — extra traffic, and when the argument is form data (`Объект.Товары`) the copy-back fails with «Нельзя изменять поле, содержащее объект данных формы».
- **Return only types the client has**: primitives, references, `Структура`, `Массив`, `Соответствие`. The thin and web clients have no `ТаблицаЗначений` or `ДеревоЗначений`; returning one fails with «Ошибка отображения типов: Отсутствует отображение для типа ValueTable». Convert to an array of structures on the server.

## Common module flags

A common module's checkboxes define its context and behavior. Combine deliberately:

- **Клиент (управляемое приложение)** — available on the client.
- **Сервер** — available on the server.
- **Вызов сервера** — client code may call its exported procedures (server call). Keep these modules focused; a server-call module is an API surface.
- **Внешнее соединение** — available via external connection / background.
- **Привилегированный** — runs with full rights, ignoring access restrictions. Use sparingly and only where justified; it bypasses RLS.
- **Повторное использование возвращаемых значений** (cached) — caches results per call/session. Excellent for rarely-changing lookups; never use for data that changes within the operation.

Convention: pure server logic → Сервер only. Client-callable API → Сервер + Вызов сервера. Shared client/server utilities → Клиент + Сервер.

## Module structure and regions

Organize modules with `#Область`/`#КонецОбласти` in the standard order so any developer can navigate them. A common managed-form module order:

```bsl
#Область ОбработчикиСобытийФормы
// ПриСозданииНаСервере, ПриОткрытии, ПередЗаписью ...
#КонецОбласти

#Область ОбработчикиСобытийЭлементовШапкиФормы
#КонецОбласти

#Область ОбработчикиСобытийЭлементовТаблицыФормы
#КонецОбласти

#Область ОбработчикиКомандФормы
#КонецОбласти

#Область СлужебныеПроцедурыИФункции
// private helpers
#КонецОбласти
```

For object/common modules: public (exported) interface first, then private helpers, each in its region.

**Documenting comments (документирующие комментарии) vs developer notes:**
- Formal doc-comments for exported (and non-trivial internal) procedures/functions are **always written in Russian**, following the standard 1C/БСП template so they remain valid in EDT tooltips and `bsl-language-server` checks:
  ```bsl
  // Возвращает итог взаиморасчётов по контрагенту на указанную дату.
  //
  // Параметры:
  //  Контрагент - СправочникСсылка.Контрагенты - контрагент, по которому рассчитывается итог.
  //  Дата       - Дата - дата, на которую выполняется расчёт.
  //
  // Возвращаемое значение:
  //  Число - сумма задолженности на указанную дату.
  //
  Функция ИтогПоКонтрагенту(Контрагент, Дата) Экспорт
  ```
- Never mix Georgian text into formal doc-comments or permanent code comments. Inside code, use Georgian **only** for temporary developer notes prefixed with `// [შენიშვნა]` (highlighting non-obvious decisions, pitfalls, or items to verify) so the user can easily find and delete them after reviewing the code.

## Naming conventions

- Identifiers in the configuration's primary language (typically Russian), CamelCase for procedures/variables: `РассчитатьСебестоимость`, `ТекущаяДата`.
- Names should read as meaningful phrases; avoid abbreviations and single letters except trivial loop counters.
- Boolean names read as predicates: `ЭтоНовый`, `ПроведениеРазрешено`.
- Export procedures forming an API get clear, stable names — renaming later breaks callers.

## Variables, parameters, and explicitness

- Declare module-level variables with `Перем` at the top; declare local intent clearly.
- Pass data through parameters rather than relying on global/module state where practical.
- Keep procedures single-purpose and short. If a procedure does three things, split it.
- Avoid `Выполнить()` and `Вычислить()` unless there is truly no declarative alternative — they block static analysis, hurt performance, and are an injection risk if fed dynamic strings.

## Exception handling and logging

Wrap operations that can fail (queries against external systems, file/HTTP work, transactions, type conversions on user input) and handle the error meaningfully:

```bsl
НачатьТранзакцию();
Попытка
    // ... атомарные операции ...
    ЗафиксироватьТранзакцию();
Исключение
    ОтменитьТранзакцию();
    ИнфОшибки = ИнформацияОбОшибке();
    ЗаписьЖурналаРегистрации(
        НСтр("ru = 'Проведение документа'; ka = 'დოკუმენტის გატარება'", Метаданные.ОсновнойЯзык.КодЯзыка),
        УровеньЖурналаРегистрации.Ошибка, , ,
        ПодробноеПредставлениеОшибки(ИнфОшибки));
    ВызватьИсключение НСтр("ru = 'Не удалось провести документ. Подробности в журнале регистрации.';
        |ka = 'დოკუმენტის გატარება ვერ მოხერხდა. დეტალები იხილეთ რეგისტრაციის ჟურნალში.'");
КонецПопытки;
```

Rules:
- `НачатьТранзакцию()` stands immediately **before** `Попытка`, never inside it — otherwise a failure of `НачатьТранзакцию` itself sends the handler to roll back a transaction that never started, and that second error hides the first.
- Always roll back the transaction in the handler.
- Log technical detail via `ЗаписьЖурналаРегистрации`. Name the event in the configuration's **main language** — the second argument of `НСтр` (`Метаданные.ОсновнойЯзык.КодЯзыка` on the server; БСП: `ОбщегоНазначения.КодОсновногоЯзыка()` in 3.x, `ОбщегоНазначенияКлиентСервер.КодОсновногоЯзыка()` in 2.x). Without it the event name follows each user's language, one event is logged under several names, and filtering the event log by event breaks.
- Show the user a clear, localized, non-technical message; never leave an empty `Исключение` block that hides the failure.

## Localizable strings with НСтр (including Georgian)

Every user-facing literal goes through `НСтр` (NStr) with language codes, so the same configuration serves Russian, Georgian, English, etc.:

```bsl
Сообщение = НСтр("ru = 'Документ проведён'; ka = 'დოკუმენტი გატარდა'; en = 'Document posted'");
```

Use the multi-line `|` continuation for longer strings. This is the mechanism that lets the 1C UI speak Georgian — relying on it is what makes "Georgian UI support" real rather than a one-off hardcode.

A string with no variant for the session's language comes back **empty**: for a user working in Georgian, `НСтр("ru = 'Документ проведён'")` returns `""`, and the user sees a blank message. So the `ka` variant is not a courtesy — leaving it out blanks the text. The same applies when you pass a language code explicitly: `НСтр("ru = '…'", "ka")` is also empty. Check which languages the configuration actually has (`Метаданные.Языки`) and which one is main — in a Georgian 1С:ERP base the main language can itself be `ka`. Escape double quotes inside `НСтр` by doubling them (`""`) and single quotes inside a variant by doubling them (`''`), or use typographic guillemets (`«...»`).

## Avoiding hardcoded values

Replace magic literals with first-class metadata:

- Statuses/types → **Перечисления** (enumerations), compared as `Перечисления.СтатусыЗаказов.Выполнен`.
- Fixed reference items → **предопределённые элементы** (predefined items), accessed by name, never by a hardcoded code/GUID.
- Tunable settings → **Константы** or settings objects, not literals in code.
- Repeated values within a routine → a named variable computed once.

## Asynchronous client model (Асинх/Ждать) and modal deprecation

The managed/web client **cannot block the UI thread**, so the old synchronous interactive methods — `Вопрос()`, `Предупреждение()`, `ВвестиЧисло/ВвестиСтроку/ВвестиДату()`, `ОткрытьФормуМодально()` — are **deprecated**. Whether they still run depends on the configuration property «Режим использования модальности»: with «Не использовать» they raise an error at run time; with «Использовать» they still work (older typical configurations such as 1С:ERP 2.0 can still ship this way). Either way, never write them in new client code. There are two non-blocking replacements; prefer the second for anything new:

1. **Callback style (`ОписаниеОповещения`)** — the original non-modal mechanism: you pass a handler that the platform calls when the user responds. Still valid, but it fragments logic across procedures.
2. **Async/await (`Асинх` / `Ждать`, platform 8.3.18+)** — the modern, preferred style. Mark the procedure/function `Асинх`; call an async method with `Ждать` and write linear code. An `Асинх` function returns an `Обещание` (Promise); `Ждать` suspends until it resolves. Use the `*Асинх` method variants: `ВопросАсинх`, `ПредупреждениеАсинх`, `ВвестиЧислоАсинх`, `ВвестиСтрокуАсинх`, `ВвестиДатуАсинх`, etc. (English syntax: `Async` / `Await`.) Not every method has an async twin: there is no `ОткрытьФормуАсинх` and no `ПоказатьВводЧислаАсинх` — forms still open with `ОткрытьФорму(...)` plus an `ОписаниеОповещения` for the close event. An unknown name is a compile error («Процедура или функция с указанным именем не определена»), so a syntax check catches an invented one.

```bsl
// ❌ deprecated for the web client - blocks the UI
Ответ = Вопрос(НСтр("ru = 'Провести документ?'; ka = 'გავატარო დოკუმენტი?'"), РежимДиалогаВопрос.ДаНет);
Если Ответ = КодВозвратаДиалога.Да Тогда // ...

// ✅ modern: Асинх + Ждать - linear code, the UI is not blocked
&НаКлиенте
Асинх Процедура ПровестиВыполнить(Команда)
    Ответ = Ждать ВопросАсинх(
        НСтр("ru = 'Провести документ?'; ka = 'გავატარო დოკუმენტი?'"),
        РежимДиалогаВопрос.ДаНет);
    Если Ответ = КодВозвратаДиалога.Да Тогда
        // [შენიშვნა] დადასტურების შემდეგ სრულდება სერვერული გამოძახება
        ПровестиНаСервере();
    КонецЕсли;
КонецПроцедуры
```

Rules: a procedure that uses `Ждать` must itself be `Асинх`; command handlers can be `Асинх`. This is a **client/UI** concern only — server code runs synchronously, so don't sprinkle `Асинх` on server methods. When the user's platform is older than 8.3.18, fall back to the callback style. If you see modal calls while reviewing code, flag them (see `code-review-checklist.md`).

## Reusing the platform and БСП (SSL)

Before writing a helper, check whether the platform or Библиотека стандартных подсистем already provides it. Common reusable areas: `ОбщегоНазначения` (CommonModule) for shared utilities (e.g., `ОбщегоНазначения.ЗначениеРеквизитаОбъекта`), date/number formatting, table-to-query conversions, user/rights helpers, file and email subsystems. Reusing БСП keeps behavior consistent with the rest of the configuration and reduces maintenance.

## Common БСП modules cheat sheet

The exact procedure names and module set depend on the deployed БСП (SSL) version — read it with `СтандартныеПодсистемыСервер.ВерсияБиблиотеки()` and check the export list of the module in the configuration at hand — but these are the modules you reach for most. Prefer them over re-implementing equivalents.

| Module | Use for |
|---|---|
| `ОбщегоНазначения` / `...Клиент` / `...КлиентСервер` | Everyday utilities: `ЗначениеРеквизитаОбъекта`, `ЗначенияРеквизитовОбъекта` (batch — avoids per-attribute reads), `СообщитьПользователю` (in `...КлиентСервер`), `ТаблицаЗначенийВМассив`, structure/table helpers, current-date helpers |
| `ОбщегоНазначения.ХранилищеОбщихНастроекСохранить` / `...Загрузить` | Saved user and form settings |
| `ОбщегоНазначения.ЗаписатьДанныеВБезопасноеХранилище` / `ПрочитатьДанныеИзБезопасногоХранилища` | Passwords and tokens — never in code, constants or ordinary attributes |
| `ДлительныеОперации` / `ДлительныеОперацииКлиент` | Run heavy work in a background job with a progress window (see `platform-mechanisms.md`) |
| `Пользователи` / `ПользователиКлиент` | Current user, admin checks, rights |
| `УправлениеДоступом` | Access groups, profiles, RLS value sets — work through this, not ad-hoc role logic |
| `УправлениеПечатью` | Standard print-form registration, batch printing, customizable templates (see `reports-skd-and-print-forms.md`) |
| `ДополнительныеОтчетыИОбработки` | Registration contract (`СведенияОВнешнейОбработке`) for external `.epf`/`.erf` without modifying the config |
| `РаботаСФайлами` | Attached files, temp storage |
| `РаботаСПочтовымиСообщениями` / `ОтправкаSMS` | Outbound email / SMS |
| `ОбновлениеИнформационнойБазы` | Data-fill handlers that run on configuration update |
| `СтроковыеФункцииКлиентСервер` | String formatting beyond `СтрШаблон` (e.g., parametrized templates) |

When in doubt whether БСП covers something, assume it might and check — re-implementing a subsystem function is a common, avoidable mistake.

## Development environment: Configurator vs 1C:EDT, platform version & verification

- **IDE.** Two environments produce the *same* BSL: the classic **Конфигуратор (Designer)** and the Eclipse-based **1С:EDT**, which stores the configuration as text (Git-friendly) and adds modern refactoring/validation. Teams increasingly develop in EDT and deploy to the same platform. The choice of IDE never changes the language or the standards — only the tooling. If the user mentions EDT, Git workflows, or a text-format export, you are in an EDT context; otherwise assume Designer.
- **Platform version.** Target the user's actual platform: don't use a feature newer than they run. Async `Асинх/Ждать` needs **8.3.18+**; **8.3.27** adds built-in WebSocket client (`WebSocketКлиентСоединения`), 1B tabular-section row limit, and formatted strings in `ТабличныйДокумент`; **8.5** introduces the new light/dark UI and format version `2.21`. Assume the **managed application** (управляемое приложение) — ordinary (обычные) forms and the thick-client-only model are legacy; only use them if the user's configuration explicitly does. When a feature you propose has a version floor, say so in Georgian so the user can confirm their platform supports it.
- **Automated verification.** When a shell and tools are available, verify BSL before delivery: platform syntax check (`1cv8.exe DESIGNER ... /CheckModules -ThinClient -Server -WebClient -ExternalConnection /Out check.log`), static analysis via **`bsl-language-server`** (catches `JoinWithVirtualTable`, `QueryInLoop`, missing `Знач`, dead code, etc.), and unit/BDD tests with **`YAxUnit`** or **`Vanessa Automation`** when configured in the repo.
