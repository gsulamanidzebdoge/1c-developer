# Locking, Transactions & Document Posting

Reference for concurrency-correct 1C code: managed data locks (управляемые блокировки), deadlock avoidance, transactions, and document posting (проведение). This is where multi-user bugs and data corruption hide, so treat it carefully.

## Contents
- Managed vs automatic lock mode
- Managed locks: how and when
- Deadlock avoidance
- Transaction discipline
- Document posting (ОбработкаПроведения)
- Object (form) locking: optimistic vs pessimistic

## Managed vs automatic lock mode

Modern configurations use the **managed lock mode** (`Управляемый`) at the configuration/object level. In this mode the developer is responsible for setting locks explicitly where business logic requires consistency (e.g., reading a balance and then writing based on it). The platform no longer escalates locks automatically the way the old automatic mode did, which means better concurrency — but only if you lock deliberately.

## Managed locks: how and when

Set a lock when you read data that you will then modify, so another session cannot change it underneath you between read and write. The classic case: posting a document that must not drive a stock balance negative.

```bsl
Блокировка = Новый БлокировкаДанных;
// ბლოკირების სივრცე თვით რეგისტრია - არა ვირტუალური ცხრილი
Элемент = Блокировка.Добавить("РегистрНакопления.ТоварыНаСкладах");
Элемент.Режим = РежимБлокировкиДанных.Исключительный; // მხოლოდ წასაკითხად - Разделяемый
Элемент.УстановитьЗначение("Склад", Склад);
// ნაკრების შეზღუდვა მონაცემთა წყაროთიც შეიძლება (მაგ., დოკუმენტის ცხრილური ნაწილით)
Блокировка.Заблокировать(); // მხოლოდ ტრანზაქციის შიგნით

// ... ამის შემდეგ ვკითხულობთ ნაშთებს და ვაფორმირებთ მოძრაობებს - მონაცემები აღარ შეიცვლება ...
```

Key points:
- The lock space is the **register itself**: `"РегистрНакопления.<Имя>"`. A virtual-table name is not a lock space — `"РегистрНакопления.ТоварыНаСкладах.Остатки"` fails at run time with «Неверное имя пространства блокировок».
- A managed lock is only meaningful **inside a transaction**; it is released when the transaction ends.
- Use `Разделяемый` (shared) when you only read and want to block writers; `Исключительный` (exclusive) when you will write.
- Constrain the lock to the **specific dimensions/values** you touch (`УстановитьЗначение`) so you don't lock the whole register and serialize unrelated work.
- Lock **before** you read the data you intend to act on — the read-then-lock order leaves a race window.

## Deadlock avoidance

Deadlocks happen when two transactions lock the same resources in opposite orders. Defenses:

1. **Consistent lock ordering.** Always acquire locks on multiple resources in the same global order across all code paths (e.g., always register A before register B). This single rule prevents most deadlocks.
2. **Lock the minimum scope.** Narrow locks (specific dimension values) collide far less than table-wide locks.
3. **Keep transactions short.** Do all slow work (queries, preparation) before opening the transaction; inside it, do only the read-lock-write that must be atomic. Never wait on user input or external calls inside a transaction.
4. **Lock early, at the right granularity.** Acquiring the needed exclusive lock up front avoids the lock-upgrade pattern (shared→exclusive) that commonly deadlocks.

## Transaction discipline

```bsl
НачатьТранзакцию();
Попытка
    // managed locks here
    // reads + writes that must be atomic
    ЗафиксироватьТранзакцию();
Исключение
    ОтменитьТранзакцию();
    ЗаписьЖурналаРегистрации(
        НСтр("ru = 'Транзакция'; ka = 'ტრანზაქცია'", Метаданные.ОсновнойЯзык.КодЯзыка),
        УровеньЖурналаРегистрации.Ошибка, , , ПодробноеПредставлениеОшибки(ИнформацияОбОшибке()));
    ВызватьИсключение;
КонецПопытки;
```

Rules: `НачатьТранзакцию()` stands immediately **before** `Попытка`, never inside it; every `НачатьТранзакцию` is paired with exactly one commit or rollback on every path; always roll back in the exception handler; don't nest business transactions casually (1C uses a transaction counter — inner "transactions" just increment it, so a single failure rolls back the whole outer scope). Don't perform interactive or long external operations inside a transaction.

## Document posting (ОбработкаПроведения)

Posting runs in the object module and writes register movements. The platform already wraps posting in a transaction and locks the records being written; your job is to compute correct movements and, where business rules require, lock and check balances.

```bsl
Процедура ОбработкаПроведения(Отказ, РежимПроведения)
    // მოძრაობების ფორმირება და ნაშთის კონტროლი

    Движения.ТоварыНаСкладах.Записывать = Истина;
    // ... ნაკრების შევსება დოკუმენტის სტრიქონებით ...

    // ჩაწერისას რეგისტრის ნაშთები იბლოკება, ამიტომ მათი შემდგომი წაკითხვა სანდოა
    Движения.ТоварыНаСкладах.БлокироватьДляИзменения = Истина;
    Движения.Записать(); // მოძრაობები იწერება და ნაშთებში უკვე აისახება

    // შემდეგ ვამოწმებთ, ხომ არ გახდა ნაშთი უარყოფითი (КоличествоОстаток < 0).
    // მოძრაობები უკვე ჩაწერილია, ამიტომ შედარება „საჭირო > ნაშთი" რაოდენობას ორჯერ გამოაკლებდა.
    // უარყოფითი ნაშთის შემთხვევაში: Отказ = Истина და შეტყობინება მომხმარებელს НСтр-ით.
КонецПроцедуры
```

Key posting rules & traps:
- **`БлокироватьДляИзменения = Истина` vs manual `БлокировкаДанных`:**
  - `БлокироватьДляИзменения = Истина` + `Движения.Записать()` (the **new posting methodology**) works in managed lock mode (raises an error in pure automatic mode) and automatically locks the written dimension combinations when the register has totals splitting enabled. Ideal when movements are known up front and you only verify `< 0` afterward.
  - Manual `БлокировкаДанных` is required when you must lock **before** computing movements (e.g., FIFO/LIFO batch allocation where balances are read first to pick batches, or locking multiple registers in a fixed global order).
- **Only call `.Записать()` explicitly when you must read back the register during the same posting.** If no balance check follows, just set `Движения.<Имя>.Записывать = Истина` and let the platform write once at the end of `ОбработкаПроведения`.
- **Period argument in `.Остатки(Период, ...)`:**
  - Empty (`,`) = **current totals** — use for **real-time (`Оперативный`)** posting so later documents' consumption is accounted for.
  - `МоментВремени()` = balance strictly *before* this document's own movements (`ВидГраницы.Исключая`).
  - `Новый Граница(МоментВремени(), ВидГраницы.Включая)` = balance *including* this document's own movements (required when checking balances at document time *after* `Движения.Записать()`).
  - Never pass raw `&Дата` — it excludes same-second documents and this document's own movements.
- **Unposting & shrinking receipts (`Приход`):** re-posting a receipt with a smaller quantity — or unposting it in `ОбработкаУдаленияПроведения` — can drive stock negative if subsequent issues already spent those units. Where strict non-negative stock is required, lock and verify balances on the removed inflow dimensions too.
- **Proactive vs retrospective control:** choose consciously — proactive control needs locking to be correct under concurrency. Form movements set-based, not row-by-row with per-row queries. Clear/rewrite movements idempotently so re-posting is safe. Respect `РежимПроведения` (Оперативный/Неоперативный).

## Object (form) locking: optimistic vs pessimistic

Separate from data locks, the platform protects interactive editing of an object:
- **Optimistic locking** detects that the object's version changed since you loaded it and prevents overwriting someone else's save (version mismatch error). It is automatic.
- **Pessimistic locking** locks the object for editing when a user opens it for change, so others get a read-only/"object is locked" state.

When writing custom save logic, surface these conditions to the user with a clear localized message rather than a raw platform error.
