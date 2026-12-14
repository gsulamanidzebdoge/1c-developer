# Configuration Extensions (Расширения конфигурации)

How to customize a vendor or third-party configuration (1С:ERP, Бухгалтерия предприятия, Управление торговлей, ЗУП, etc.) **without modifying the original** and **without taking it off support** (без снятия с поддержки). This is the modern, update-safe way to adapt typical configurations and is usually the right answer when the user works on top of a standard solution rather than an in-house config. Explain the design in Georgian during the analysis step and justify why an extension (not a direct change) is the correct vehicle.

## Contents
- When to use an extension vs. changing the configuration directly
- How an extension attaches: borrowing vs. own objects
- Module method annotations and execution order
- Choosing the right annotation (the decision that matters most)
- Using &Вместо cleanly (and why we do not use &ИзменениеИКонтроль)
- Update resilience and what breaks on a base update
- Safe mode, privileges, and scope
- Practical checklist

## When to use an extension vs. changing the configuration directly

- **On a supported vendor configuration → always prefer an extension.** Direct edits force you to take the config off support (снять с поддержки), which makes every future vendor update a painful manual merge. An extension keeps the base intact and is re-applied on top after each update.
- **On an in-house configuration you fully own →** changing the configuration directly is fine; an extension adds indirection you may not need. Use extensions here only to isolate optional/region-specific functionality or to stage risky changes.
- **Rule of thumb:** the more "typical" (vendor-maintained) the configuration, the stronger the case for an extension.

## How an extension attaches: borrowing vs. own objects

An extension is a small, separate configuration that the platform merges with the base at runtime. Two ways to add behavior:

1. **Own objects.** Add new catalogs, documents, registers, common modules, reports, roles, subsystems, etc. that live entirely in the extension. Put as much of your custom logic here as possible — it is fully yours and is unaffected by base updates.
2. **Borrowed objects (заимствованные объекты).** Pull an existing base object into the extension to attach to it: add an attribute/form/command, or override module methods via annotations. Borrow the *minimum* surface you need.

**Core discipline:** in a borrowed module write **only** the interception code (the annotated handlers that hook the base method); put the actual business logic in your **own** common module and call into it. This keeps borrowed modules thin, makes your changes obvious against the standard, and minimizes what must be re-checked when the vendor changes that base method.

## Module method annotations and execution order

To hook a procedure/function of a borrowed module, declare a method in the extension module with one of these annotations:

- `&Перед("ИмяМетода")` (Before) — your code runs **before** the base method.
- `&После("ИмяМетода")` (After) — your code runs **after** the base method (most common for "also do X").
- `&Вместо("ИмяМетода")` (Instead) — your code **replaces** the base method, with the option to invoke the original explicitly via `ПродолжитьВызов(...)`.

**Do NOT use `&ИзменениеИКонтроль`.** In this workflow, `&ИзменениеИКонтроль` (`#Вставка`/`#Удаление`) is prohibited — use `&Перед`/`&После`, `&Вместо`, or another clean alternative (event subscriptions, own commands/forms/modules).

```bsl
// Расширение модуля объекта Документ.РеализацияТоваровУслуг
&После("ОбработкаПроведения")
Процедура Расш_ОбработкаПроведения(Отказ, РежимПроведения)
    // [შენიშვნა] ნასესხებ მოდულში მხოლოდ გამოძახებაა — მთელი ბიზნეს-ლოგიკა საკუთარ საერთო მოდულშია
    МойМодуль.ДобавитьДвиженияПоУчетуТары(ЭтотОбъект, Отказ);
КонецПроцедуры
```

**Execution order** when several extensions hook the same method follows two rules:
1. Extensions are ordered first by **Purpose (Назначение)**: `Исправление` (Patch) → `Адаптация` (Customization) → `Дополнение` (Add-on), and within the same purpose by attachment order (`Ext1` applied before `Ext2`, so `Ext2` sits as the outer layer).
2. Execution wraps like concentric layers (a matryoshka): `Ext2.&Перед` → `Ext1.&Перед` → base method (or `&Вместо`) → `Ext1.&После` → `Ext2.&После`. In other words, `&Перед` handlers run outer-to-inner (reverse order), while `&После` handlers run inner-to-outer (**forward** order).

Do **not** design logic that depends on the relative order of two different extensions — it is fragile. Keep each hook independent and commutative where possible.

## Choosing the right annotation (the decision that matters most)

- **Prefer `&После` / `&Перед` (or own objects / event subscriptions) first.** Whenever wrapping the base method or subscribing to an event suffices, they leave the base method untouched and keep the extension simple, readable, and resilient.
- **When you need to change behavior inside a base method, use `&Вместо` (or another clean alternative) — never `&ИзменениеИКонтроль`.** Call `ПродолжитьВызов(...)` whenever the original base logic still applies, keep the override short and readable, and put your custom logic in your own common module.

## Using &Вместо cleanly (and why we do not use &ИзменениеИКонтроль)

We deliberately avoid `&ИзменениеИКонтроль` (`#Вставка`/`#Удаление`) because copying large base methods with preprocessor patches makes code hard to read and modify, bloats diffs, and causes extensions to fail to attach on harmless vendor edits. Instead, prefer `&Перед`/`&После` or a clean `&Вместо` (or an alternative such as an event subscription or separate command):

```bsl
// Расширение модуля: перехват через &Вместо с делегированием логики в собственный общий модуль
&Вместо("ЗаполнитьЦеныПоУмолчанию")
Процедура Расш_ЗаполнитьЦеныПоУмолчанию(Парам)
    // [შენიშვნა] თუ საბაზო ლოგიკაც გვჭირდება, ჯერ ვიძახებთ ПродолжитьВызов(Парам), შემდეგ ვამატებთ ჩვენს კორექტირებას
    ПродолжитьВызов(Парам);
    Парам.Цена = МойМодуль.СкорректироватьЦену(Парам.Цена, Парам.Контрагент);
КонецПроцедуры
```

When the base method cannot be wrapped with `ПродолжитьВызов(...)` and must be replaced completely:
- Keep the `&Вместо` method as simple and readable as possible — delegate custom business logic to your own common module so a developer can understand and modify it without wading through copied vendor boilerplate.
- Note in a brief Russian comment (and in your Georgian explanation) which base method is replaced and why, so it is straightforward to audit after a vendor update.

## Update resilience and what breaks on a base update

- Re-test the extension after **every** base configuration update. The platform flags borrowed objects/methods whose base definition changed.
- `&Вместо` and direct property overrides are the most likely to drift silently — audit them first after an update.
- Keep a short note (in the extension or a doc) of *why* each borrowed method is hooked, so the next update review is fast.
- Name your added objects/attributes with a consistent prefix (e.g., `Расш_`, or a company prefix) so they are instantly distinguishable from base metadata.

## Safe mode, privileges, and scope

- Extensions can be attached in **safe mode** (безопасный режим), which restricts dangerous operations (external resources, privileged access). Configuration extensions developed in Designer typically run unrestricted; understand the deployment's safe-mode policy before relying on file/COM/external calls.
- An extension defines its own **roles**; access changes ship with the extension rather than being bolted onto base roles.
- Extensions cannot do *everything* — some base objects/properties are not extendable. If a requirement cannot be met by an extension, say so in the analysis step and discuss the trade-off (e.g., requesting a vendor change, or, as a last resort, a supported modification) rather than forcing a brittle `&Вместо`.

## Practical checklist

- Is this a supported vendor config? → extension, not a direct edit.
- Is custom logic in my **own** module, with borrowed modules holding only thin hooks?
- Did I avoid `&ИзменениеИКонтроль` completely — using `&После`/`&Перед` first, and `&Вместо` (with `ПродолжитьВызов(...)` where applicable) or another clean alternative when base behavior must change?
- Are added objects clearly prefixed?
- Did I note the re-test-after-update obligation for the user, in Georgian?
