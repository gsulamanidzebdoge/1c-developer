# Reports (СКД / DCS), Print Forms & БСП External Extensions

Reference for building analytical reports with **СКД (Система компоновки данных / Data Composition System)**, tabular print forms (`ТабличныйДокумент` / MXL), and БСП-integrated external reports/processors (`СведенияОВнешнейОбработке`). These make up a large share of everyday 1C development. Explain the report/print design in Georgian (step 1) and write clean Russian-syntax BSL by default.

## Contents
- СКД (Data Composition System) architecture & query rules
- Virtual-table parameters and balance roles (the #1 СКД trap)
- Programmatic СКД execution (`ПриКомпоновкеРезультата` & code-driven runs)
- Print forms (`ТабличныйДокумент`) and БСП «Печать»
- БСП «Дополнительные отчёты и обработки» (`СведенияОВнешнейОбработке`)
- Common anti-patterns

## СКД (Data Composition System) architecture & query rules

Prefer **СКД** over hand-coded report loops for every analytical report: users get filtering, grouping, conditional appearance, drill-down (`расшифровка`), Excel/PDF export, and saved variants out of the box.

Write the СКД dataset query for the **query builder** (конструктор схемы компоновки данных), not as a static query:

- **Put optional filters inside `{ГДЕ ...}`, not hard `ГДЕ`.** Expressions in `{ГДЕ ...}` are injected into the generated SQL *only* when the user sets a filter on those fields (and push down cleanly into virtual-table parameters). Hard-coding optional filters in `ГДЕ` or leaving `{}` out forces full scans or disables user filter pushdown.
- **Keep `{ВЫБРАТЬ ...}` aligned with real fields** so СКД omits unused columns and unnecessary left joins when the user hides them.
- **Stage virtual tables in temp tables (`ПОМЕСТИТЬ ... ИНДЕКСИРОВАТЬ ПО`)** inside the СКД batch query whenever you join two virtual tables or join a virtual table with another table — the same `JoinWithVirtualTable` rule from `query-language-and-optimization.md` applies here.
- **Mark mandatory helper fields `ОБЯЗАТЕЛЬНЫЕ`** in `{ПОЛЯ}` if a calculated field or resource depends on a column the user might not select directly.

```bsl
// Запрос набора данных СКД по остаткам и оборотам
ВЫБРАТЬ
    Обороты.Склад КАК Склад,
    Обороты.Номенклатура КАК Номенклатура,
    Обороты.Период КАК Период,
    Обороты.КоличествоНачальныйОстаток КАК КоличествоНачальныйОстаток,
    Обороты.КоличествоПриход КАК КоличествоПриход,
    Обороты.КоличествоРасход КАК КоличествоРасход,
    Обороты.КоличествоКонечныйОстаток КАК КоличествоКонечныйОстаток
ИЗ
    РегистрНакопления.ТоварыНаСкладах.ОстаткиИОбороты(
            &НачалоПериода,
            &КонецПериода,
            День,
            ,
            {(Склад).* КАК Склад,
            (Номенклатура).* КАК Номенклатура}) КАК Обороты
```

(When a query also selects fields from non-virtual tables, place their optional user filters in `{ГДЕ ...}` rather than repeating filters already inside the virtual-table `{...}` parameter.)

## Virtual-table parameters and balance roles (the #1 СКД trap)

Two configuration details break more СКД reports than anything else:

1. **End-of-period truncation (`00:00:00`).** When the user picks a date range with `СтандартныйПериод` (or plain `Дата` parameters), `&КонецПериода` can arrive as `YYYY-MM-DD 00:00:00`, dropping the entire final day. Configure the СКД parameter expression for `КонецПериода` as:
   - `КонецПериода(&Период.ДатаОкончания, "День")` (when driven by a `СтандартныйПериод` parameter `Период`, with `НачалоПериода` / `КонецПериода` marked `ОграничениеДоступности = Истина`), or
   - `?( &КонецПериода = Дата(1, 1, 1), Неопределено, КонецПериода(&КонецПериода, "День") )` for a standalone end-date parameter.
2. **Balance roles (`Роли`) on `ОстаткиИОбороты`.** If `КоличествоНачальныйОстаток` and `КоличествоКонечныйОстаток` do not have their **Роль** set to `НачальныйОстаток` / `КонечныйОстаток` (with the same `Группа` name, e.g. `Количество`, and `Период` marked with role `Период` + order `1`), СКД **sums** opening and closing balances across days/months instead of taking the first opening and last closing value! Always verify `Роли` when `Автозаполнение` is turned off or when balances come through a temp table.

**Resources vs calculated fields:**
- Define aggregations (`Сумма(...)`, `Количество(Различные ...)`, `Максимум(...)`) on the **Ресурсы** tab; use `ВычислитьВыражение(...)` / `ВычислитьВыражениеСГруппировкойМассив(...)` for running totals, period-over-period deltas, or share-of-total calculations (`ВычислитьВыражение("Сумма(Сумма)", "ОбщийИтог")`).
- Use **Вычисляемые поля** for row-level expressions (e.g., `Сумма - Себестоимость`), and handle division by zero with `Выбор Когда Знаменатель = 0 Тогда 0 Иначе Числитель / Знаменатель Конец`.

## Programmatic СКД execution (`ПриКомпоновкеРезультата` & code-driven runs)

Override `ПриКомпоновкеРезультата` in the report's object module only when standard declarative СКД cannot express the requirement (e.g., injecting an external `ТаблицаЗначений` dataset, post-processing the `ТабличныйДокумент`, or computing custom parameter values). Always set `СтандартнаяОбработка = Ложь` when outputting manually.

```bsl
#Область ОбработчикиСобытий

Процедура ПриКомпоновкеРезультата(ДокументРезультат, ДанныеРасшифровки, СтандартнаяОбработка)

    СтандартнаяОбработка = Ложь;

    Настройки = КомпоновщикНастроек.ПолучитьНастройки();
    Схема = ПолучитьМакет("ОсновнаяСхемаКомпоновкиДанных");

    // 1. Компоновка макета
    КомпоновщикМакета = Новый КомпоновщикМакетаКомпоновкиДанных;
    МакетКомпоновки = КомпоновщикМакета.Выполнить(Схема, Настройки, ДанныеРасшифровки);

    // 2. Инициализация процессора компоновки
    // [შენიშვნა] გარე ნაკრების (ТаблицаЗначений) არსებობისას მესამე პარამეტრად გადაეცემა ВнешниеНаборыДанных
    ПроцессорКомпоновки = Новый ПроцессорКомпоновкиДанных;
    ПроцессорКомпоновки.Инициализировать(МакетКомпоновки, , ДанныеРасшифровки);

    // 3. Вывод результата в табличный документ
    ПроцессорВывода = Новый ПроцессорВыводаРезультатаКомпоновкиДанныхВТабличныйДокумент;
    ПроцессорВывода.УстановитьДокумент(ДокументРезультат);
    ПроцессорВывода.Вывести(ПроцессорКомпоновки);

КонецПроцедуры

#КонецОбласти
```

To pull СКД output into a `ТаблицаЗначений` on the server (e.g., for an integration or background job), swap `ПроцессорВыводаРезультатаКомпоновкиДанныхВТабличныйДокумент` for `ПроцессорВыводаРезультатаКомпоновкиДанныхВКоллекциюЗначений` and call `ПроцессорВывода.УстановитьОбъект(ТаблицаРезультата)`.

## Print forms (`ТабличныйДокумент`) and БСП «Печать»

In БСП-based configurations (1С:ERP, УТ 11, БП 3, ЗУП 3), integrate print forms through the **«Печать»** subsystem (`УправлениеПечатью`) in the document's **manager module** (`МодульМенеджера`), never by hardcoding form buttons:

1. Declare commands in `ДобавитьКомандыПечати(КомандыПечати) Экспорт` (with localized `Представление` via `НСтр(..., ka = '...')`).
2. Implement `Печать(МассивОбъектов, КоллекцияПечатныхФорм, ОбъектыПечати, ПараметрыВывода) Экспорт`.
3. **Batch rule (critical):** `МассивОбъектов` can contain 1 or 500 selected documents from a list form. Fetch all headers and tabular sections in **one** set-based query (`ГДЕ Ссылка В (&МассивОбъектов)`), group/iterate over the query selection, and never run a query or call `.ПолучитьОбъект()` per document inside a loop!

```bsl
#Область ПрограммныйИнтерфейс

// Формирует печатные формы по стандартному контракту подсистемы БСП «Печать».
//
// Параметры:
//  МассивОбъектов        - Массив из ДокументСсылка.РеализацияТоваров - печатаемые документы.
//  КоллекцияПечатныхФорм - ТаблицаЗначений - коллекция запрашиваемых печатных форм.
//  ОбъектыПечати         - СписокЗначений - соответствие областей табличного документа ссылкам.
//  ПараметрыВывода       - Структура - параметры вывода печатных форм.
//
Процедура Печать(МассивОбъектов, КоллекцияПечатныхФорм, ОбъектыПечати, ПараметрыВывода) Экспорт

    Если НЕ УправлениеПечатью.НужноПечататьМакет(КоллекцияПечатныхФорм, "Накладная") Тогда
        Возврат;
    КонецЕсли;

    ТабличныйДокумент = СформироватьПечатнуюФормуНакладная(МассивОбъектов, ОбъектыПечати);
    УправлениеПечатью.ВывестиТабличныйДокументВКоллекцию(
        КоллекцияПечатныхФорм,
        "Накладная",
        НСтр("ru = 'Расходная накладная'; ka = 'გასავლის ზედნადები'"),
        ТабличныйДокумент);

КонецПроцедуры

#КонецОбласти

#Область СлужебныеПроцедурыИФункции

Функция СформироватьПечатнуюФормуНакладная(МассивОбъектов, ОбъектыПечати)

    ТабличныйДокумент = Новый ТабличныйДокумент;
    ТабличныйДокумент.ИмяПараметровПечати = "ПАРАМЕТРЫ_ПЕЧАТИ_РеализацияТоваров_Накладная";
    ТабличныйДокумент.ОтображатьСетку = Ложь;
    ТабличныйДокумент.ТолькоПросмотр = Истина;

    Макет = ПолучитьМакет("ПФ_MXL_Накладная");
    ОбластьШапка  = Макет.ПолучитьОбласть("Шапка");
    ОбластьСтрока = Макет.ПолучитьОбласть("Строка");
    ОбластьПодвал = Макет.ПолучитьОбласть("Подвал");

    // [შენიშვნა] ВыполнитьПакет ორი მოთხოვნით (შაპკები + სტრიქონები): ცარიელ დოკუმენტზე NULL სტრიქონი არ ჩნდება და ИТОГИ-ს NULL შაპკის ხაფანგიც აცილებულია
    Запрос = Новый Запрос;
    Запрос.Текст =
        "ВЫБРАТЬ
        |    Док.Ссылка КАК Ссылка,
        |    Док.Номер КАК Номер,
        |    Док.Дата КАК Дата,
        |    Док.Контрагент.Наименование КАК Контрагент,
        |    Док.СуммаДокумента КАК СуммаДокумента
        |ИЗ
        |    Документ.РеализацияТоваров КАК Док
        |ГДЕ
        |    Док.Ссылка В (&МассивОбъектов)
        |УПОРЯДОЧИТЬ ПО
        |    Док.Дата,
        |    Док.Ссылка
        |;
        |
        |////////////////////////////////////////////////////////////////////////////////
        |ВЫБРАТЬ
        |    Строки.Ссылка КАК Ссылка,
        |    Строки.Номенклатура.Наименование КАК Номенклатура,
        |    Строки.Количество КАК Количество,
        |    Строки.Сумма КАК Сумма
        |ИЗ
        |    Документ.РеализацияТоваров.Товары КАК Строки
        |ГДЕ
        |    Строки.Ссылка В (&МассивОбъектов)
        |УПОРЯДОЧИТЬ ПО
        |    Строки.Ссылка,
        |    Строки.НомерСтроки";
    Запрос.УстановитьПараметр("МассивОбъектов", МассивОбъектов);

    РезультатыПакета = Запрос.ВыполнитьПакет();
    ВыборкаШапок = РезультатыПакета[0].Выбрать();
    ТаблицаСтрок = РезультатыПакета[1].Выгрузить();
    ТаблицаСтрок.Индексы.Добавить("Ссылка");

    ОтборПоСсылке = Новый Структура("Ссылка");
    ПервыйДокумент = Истина;

    Пока ВыборкаШапок.Следующий() Цикл
        Если НЕ ПервыйДокумент Тогда
            ТабличныйДокумент.ВывестиГоризонтальныйРазделительСтраниц();
        КонецЕсли;
        ПервыйДокумент = Ложь;

        НомерПервойСтроки = ТабличныйДокумент.ВысотаТаблицы + 1;

        ОбластьШапка.Параметры.Заполнить(ВыборкаШапок);
        ОбластьШапка.Параметры.ДатаСтрокой = Формат(ВыборкаШапок.Дата, "ДЛФ=Д");
        ТабличныйДокумент.Вывести(ОбластьШапка);

        ОтборПоСсылке.Ссылка = ВыборкаШапок.Ссылка;
        Для Каждого СтрокаТовара Из ТаблицаСтрок.НайтиСтроки(ОтборПоСсылке) Цикл
            ОбластьСтрока.Параметры.Заполнить(СтрокаТовара);
            ТабличныйДокумент.Вывести(ОбластьСтрока);
        КонецЦикла;

        ОбластьПодвал.Параметры.ИтогоСумма = ВыборкаШапок.СуммаДокумента;
        ТабличныйДокумент.Вывести(ОбластьПодвал);

        // [შენიშვნა] აუცილებელია БСП-ის ჯგუფური ბეჭდვისა და ცალკე ფაილებად შენახვისთვის
        УправлениеПечатью.ЗадатьОбластьПечатиДокумента(
            ТабличныйДокумент, НомерПервойСтроки, ОбъектыПечати, ВыборкаШапок.Ссылка);
    КонецЦикла;

    Возврат ТабличныйДокумент;

КонецФункции

#КонецОбласти
```

For multi-language print forms (e.g., Georgian + Russian/English), either keep localized parameter values via `НСтр(..., КодЯзыка)` or select a language-specific template layout (`ПолучитьМакет("ПФ_MXL_Накладная_" + КодЯзыка)`). Format dates and numbers with locale-aware `Формат(Дата, "ДЛФ=Д")` and `Формат(Сумма, "ЧДЦ=2")`.

## БСП «Дополнительные отчёты и обработки» (`СведенияОВнешнейОбработке`)

When delivering a standalone `.epf` / `.erf` to register inside БСП without modifying the configuration, export `СведенияОВнешнейОбработке()` in `ObjectModule.bsl`. Keep `БезопасныйРежим = Истина` by default; request `Ложь` (or explicit БСП `Разрешения`) only when the processor genuinely accesses external HTTP/files/COM.

```bsl
#Область ПрограммныйИнтерфейс

// Возвращает сведения о внешней обработке для регистрации в БСП.
//
// Возвращаемое значение:
//  Структура - параметры регистрации дополнительной обработки/печатной формы.
//
Функция СведенияОВнешнейОбработке() Экспорт

    ПараметрыРегистрации = ДополнительныеОтчетыИОбработки.СведенияОВнешнейОбработке("2.1.3.1");
    ПараметрыРегистрации.Вид = ДополнительныеОтчетыИОбработкиКлиентСервер.ВидОбработкиПечатнаяФорма();
    ПараметрыРегистрации.Наименование = НСтр("ru = 'Расходная накладная (расш.)'; ka = 'გასავლის ზედნადები (გაფ.)'");
    ПараметрыРегистрации.Версия = "1.0.0";
    ПараметрыРегистрации.БезопасныйРежим = Истина;
    ПараметрыРегистрации.Информация = НСтр(
        "ru = 'Внешняя печатная форма накладной'; ka = 'ზედნადების გარე ბეჭდვითი ფორმა'");
    ПараметрыРегистрации.Назначение.Добавить("Документ.РеализацияТоваров");

    НоваяКоманда = ПараметрыРегистрации.Команды.Добавить();
    НоваяКоманда.Идентификатор = "Накладная";
    НоваяКоманда.Представление = НСтр("ru = 'Расходная накладная'; ka = 'გასავლის ზედნადები'");
    НоваяКоманда.Использование = ДополнительныеОтчетыИОбработкиКлиентСервер.ТипКомандыВызовСерверногоМетода();
    НоваяКоманда.ПоказыватьОповещение = Ложь;
    НоваяКоманда.Модификатор = "ПечатьMXL";

    Возврат ПараметрыРегистрации;

КонецФункции

#КонецОбласти
```

Note: check the configuration's БСП version before hardcoding the version string passed to `ДополнительныеОтчетыИОбработки.СведенияОВнешнейОбработке(...)` — older configs without that helper build the same `Структура` and `ТаблицаЗначений` (`Команды`) manually. With cc-1c-skills installed, `epf-bsp-init` and `epf-bsp-add-command` scaffold this cleanly.

## Common anti-patterns

- **Querying inside a print loop** over `МассивОбъектов` (or calling `Ссылка.ПолучитьОбъект()` to read attributes) — always query all references in one batch.
- **Missing balance roles** on `ОстаткиИОбороты` in СКД — opening and closing balances silently double-sum across periods.
- **Hard-coded `ГДЕ` instead of `{ГДЕ ...}`** in СКД — breaks user filters or blocks SQL pushdown into virtual tables.
- **`&КонецПериода` left at `00:00:00`** — silently omits the last day of the report period.
- **Defaulting `БезопасныйРежим = Ложь`** on external processors that only run queries and print — violates least privilege and triggers security alarms for administrators.
