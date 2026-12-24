# Как считаются ведомости и показатели Oazis (подробно для аналитика)

Актуальность кода и схемы: **24.12.2026**. База общая для **Oazis-Park** и **Oazis-Car-Fleet** (в docker обычно `oazis_shared` / `oazis_mysql-dev`, MySQL 8, порт 3306).

Документ дополняет [database-schema-analytics.md](database-schema-analytics.md): там описание таблиц и связей, здесь — **как из таблиц получаются цифры ведомости**, формулы, порядок округления и готовые SQL-запросы для проверки.

Ключевой код:
- `Oazis-Park/app/Services/Zoho/DriverProfitReportService.php` — расчёт ведомости, топливо, сохранение в БД и Zoho, перенос «Ведомости», `Cash_Flow`.
- `Oazis-Park/app/Services/Zoho/DriverProfitCalcScope.php` — пакетная загрузка тех же данных (фильтры должны совпадать с одиночным расчётом).
- `Oazis-Park/app/Services/WorkVariants/WeekVariantSplit.php` — деление недели между несколькими вариантами.
- `Oazis-Park/app/Services/WorkVariants/DriverWorkVariantHistoryService.php`, `WorkVariantOptionHistoryService.php` — выбор варианта и условий на период.
- `Oazis-Park/app/Services/Fuel/FuelConsumptionReader.php` — строки топлива Orlen + UTA.
- `Oazis-Park/app/Services/Zoho/DriverInsuranceFundService.php` — страховой фонд из Zoho CRM `Contacts.Insurance_Fund`.

> Важно: страховой фонд (`Insurance_Fund`) и часть служебных полей Zoho **не хранятся отдельными колонками** в MySQL. Они лежат только в JSON `payload` / `components` отчёта или в самом Zoho. Ниже у каждой цифры указано, где она хранится.

---

## Оглавление

1. [Главное за минуту](#главное-за-минуту)
2. [Соглашения и период](#соглашения-и-период)
3. [Схема данных для расчёта](#схема-данных-для-расчёта)
4. [Входные суммы по платформам](#входные-суммы-по-платформам)
5. [Рабочие дни, машины, вариант и условия](#рабочие-дни-машины-вариант-и-условия)
6. [Формулы ведомости](#формулы-ведомости)
7. [Неделя с несколькими вариантами](#неделя-с-несколькими-вариантами)
8. [Топливо (Orlen + UTA) и делитель](#топливо-orlen--uta-и-делитель)
9. [Финансовые проводки, Cash_Flow, «Ведомость» и страховой фонд](#финансовые-проводки-cash_flow-ведомость-и-страховой-фонд)
10. [Сохранение, payload, знаки и Zoho](#сохранение-payload-знаки-и-zoho)
11. [Сверка и проверка SQL](#сверка-и-проверка-sql)
12. [Где смотреть код и миграции](#где-смотреть-код-и-миграции)

---

## Главное за минуту

Одна строка `zoho_driver_profit_reports` = **один водитель + один период** (`driver_id`, `period_start_date`, `period_end_date`). Период обычно неделя, даты **включительно**.

Цепочка расчёта:

```mermaid
flowchart TB
    S["Сводки Uber / FreeNow / Bolt"] --> G["Gross_Profit по платформам"]
    U["uber_payments.income_fee"] --> GE["gross_earning: база 1 процента брутто"]
    CAL["cell_statuses + statuses"] --> WD["worked_days и рабочие даты"]
    CAL --> V["Машины периода"]
    USE["driver_vehicle_usage_periods"] --> V
    VAR["driver_work_variant_periods + work_variant_option_periods"] --> C["Аренда, комиссия, флаги, фонд"]
    V --> C
    FIN["driver_financial_items + categories"] --> CF["Cash_Flow, статьи, Ведомость"]
    FUEL["orlen + uta fuel consumptions"] --> F["Fuel, Orlen, UTA"]
    V --> F
    CAL --> F
    G --> R["Salary и Total"]
    GE --> R
    WD --> R
    C --> R
    F --> R
    R --> DB[("zoho_driver_profit_reports")]
    CF --> DB
    R --> Z["Zoho CRM Client_Reports"]
```

Коротко формулы:

| Показатель | Формула (до округления, если не указано иное) |
|---|---|
| `Gross_Profit_Uber` | `round(Cash_Uber + round(uberNet, 2), 2)` |
| `Gross_Profit_Freenow` | `freenowNet` (это же `net_earnings`) |
| `Gross_Profit_Bolt` | `boltNet` (это же `net_earnings`) |
| `Gross_Profit` | `Gross_Profit_Uber + Gross_Profit_Freenow + Gross_Profit_Bolt` |
| `Cash` | `Cash_Uber + Cash_Bolt + Cash_Freenow` |
| `Cash_Flow` | сумма проводок периода (кроме категорий «ДТП» и «Ведомость») + «Ведомость» прошлой ведомости |
| `VAT_8` | при `worked_days > 0`: `round(Gross_Profit * commission_percent / 100, 2)` |
| `Rental_Price` | при `worked_days > 0`: `round(worked_days * rental_price / 7, 2)` |
| `Partner_Services` | при условиях: `45` для Лодзи, иначе `165` (в мульти-варианте — доля по дням) |
| `Commission_Brutto` | при условиях: `round(gross_earning_total * 1%, 2)` (только Лодзь; в мульти-варианте — доля по дням) |
| `Mileage_Penalty` | при условиях: `ceil((mileage_km - 2500) / 500) * 100` (точная граница — предыдущий блок; в мульти-варианте — доля по дням) |
| `Salary` | `round(Gross_Profit - Rental_Price - Partner_Services - VAT_8, 2)` |
| `Total` | `round(Gross_Profit - Cash - VAT_8 - Commission_Brutto - Rental_Price - Fuel - Mileage_Penalty - Partner_Services, 2)` |

Контрольная связь (с точностью до центов из-за независимого округления):

```text
Salary - Total = Cash + Commission_Brutto + Fuel + Mileage_Penalty
```

То есть `Total` — это то, что остаётся после вычета налички, комиссий, аренды, топлива, пробега и партнёрских услуг. `Salary` — доход водителя после аренды, партнёрских услуг и НДС/комиссии, но **до** вычета налички, топлива, пробега и 1% брутто.

---

## Соглашения и период

### Даты периода

Параметры расчёта: `startDate`, `endDate` — обе даты включительно, формат `YYYY-MM-DD`.

| Источник | Условие периода |
|---|---|
| `zoho_uber_summaries` | `report_start_date = startDate`, `report_end_date = endDate + 1 день` |
| `zoho_freenow_summaries` | `report_start_date = startDate`, `report_end_date = endDate` |
| `zoho_bolt_secret_summaries` | `report_start_date = startDate`, `report_end_date = endDate` |
| `uber_payments` (для `gross_earning_uber`) | `period_start_date = startDate`, `period_end_date = endDate + 1 день` |
| `cell_statuses`, `driver_vehicle_usage_periods`, топливо, фин. проводки | даты/интервалы, пересекающие `[startDate, endDate]` включительно |

У Uber сдвиг конца периода на `+1 день` — особенность загрузки/сводок Uber. В `zoho_driver_profit_reports.uber_report_end_date` сохраняется именно `endDate + 1`.

### `report_type`

В сводках `zoho_uber_summaries`, `zoho_freenow_summaries`, `zoho_bolt_secret_summaries` всегда фильтр:

```sql
report_type = 'Еженедельный'
```

Строка должна совпадать точно, с кириллицей. Сводка ищется по `driver_id`, а не по Zoho ID водителя. По одному водителю и периоду может быть **несколько строк** (города/страны/аккаунты/конфиги), поэтому все суммы ниже — это `SUM(...)` по всем подходящим строкам.

### Когда ведомость не считается

`upsertReportForDriver()` проверяет `drivers.enable_reports` (через связь `zoho_drivers.zoho_id → zoho_drivers.driver_id → drivers.id`). Если флаг явно `0/false`, возвращается `action = skipped`, запись не создаётся и не обновляется. Если водитель не найден или колонки нет — ограничение не применяется.

### Округление

Расчёт на PHP, в основном `round($value, 2)` (округление половины от нуля). Важные места:
- каждая платформенная сумма `Cash_*`, `Gross_Profit_*`, `VAT_8_*` округляется до 2 знаков;
- `VAT_8` округляется отдельно от `VAT_8_Uber + VAT_8_Freenow + VAT_8_Bolt`, поэтому сумма платформенных НДС может отличаться от `VAT_8` на 0.01;
- в мульти-варианте НДС считается по долям и округляется **один раз на платформу** в конце, а не по каждому куску;
- `Salary` и `Total` округляются каждый отдельно;
- в SQL MySQL `ROUND` на `DECIMAL` обычно даёт тот же результат, но при сравнении PHP-расчёта и SQL возможны расхождения в 1 цент из-за float-арифметики и разного порядка округления. Для сверки допускайте `±0.02`.

### Где лежит результат

| Где | Что |
|---|---|
| `zoho_driver_profit_reports` | плоские колонки для отчётов + JSON `payload`, `components`, `sources`, `vehicles` |
| `payload` | полный набор полей, которые уходят в Zoho `Client_Reports` (плюс служебные `statement`, `previous_balance`, `work_days`, `insurance_fund`) |
| `components` | промежуточные компоненты расчёта (доли, база, worked_days, rental_weekly, причина отказа от партнёрских и т.п.) |
| Zoho CRM `Client_Reports` | поля из `payload` после преобразований знаков (см. раздел 10) |

---

## Схема данных для расчёта

### Что читается для ведомости

| Блок | Таблицы | Зачем |
|---|---|---|
| Водитель и Zoho | `drivers`, `zoho_drivers` | ФИО, город, флаги `enable_reports`, маппинг Zoho ID → внутренний ID |
| Сводки платформ | `zoho_uber_summaries`, `zoho_freenow_summaries`, `zoho_bolt_secret_summaries` | `net_earnings`, `gross_earnings`, `cash_gross_earnings` / `collected_cash`, `trips_count`, `report_mileage` |
| Uber Payments | `uber_payments`, `uber_drivers`, `driver_platform_ids` | `gross_earning_uber = SUM(income_fee)` и сопоставление UUID/имени |
| Календарь | `cell_statuses`, `statuses`, `driver_transitions` | рабочие дни, машины, владение машиной для топлива, время переходов |
| Машины | `driver_vehicle_usage_periods`, `driver_vehicle_assignments`, `vehicles` | машины периода, основная машина, аренда/город машины |
| Варианты | `driver_work_variant_periods`, `driver_work_variants`, `work_variants`, `work_variant_option_periods`, `zoho_work_variants` | аренда, %, флаги, цель фонда; мульти-вариант |
| Финансы | `driver_financial_items`, `driver_financial_item_categories` | проводки, статьи, «Ведомость», `Cash_Flow` |
| Топливо | `orlen_fuel_card_consumptions`, `uta_fuel_card_consumptions` | `total` и момент транзакции |
| Результат | `zoho_driver_profit_reports` | ведомость, предыдущая ведомость для `previous_balance`/`statement` |

### Ключевые таблицы и поля

#### `zoho_driver_profit_reports`

| Поле | Тип | Комментарий |
|---|---|---|
| `id` | BIGINT PK | |
| `driver_id` | BIGINT FK → `drivers.id` | UQ вместе с датами периода |
| `driver_zoho_id` | VARCHAR(32) | Zoho ID водителя |
| `period_start_date`, `period_end_date` | DATE | период включительно |
| `uber_report_end_date` | DATE | `period_end_date + 1 день` |
| `zoho_record_id` | VARCHAR(32) | ID записи в Zoho `Client_Reports` |
| `calc_uid` | VARCHAR(64) | идентификатор расчёта |
| `name`, `period` | VARCHAR | например `Иван Иванов 01.06–07.06`, `2026-06-01 - 2026-06-07` |
| `salary` | DECIMAL(12,2) | `Salary` |
| `balance` | DECIMAL(12,2) | остаток; при создании = `Salary`, при обновлении существующее значение не перетирается |
| `actually_issued` | DECIMAL(12,2) | сумма статьи «Ведомость» за этот период |
| `fuel`, `total` | DECIMAL(12,2) | `Fuel`, `Total` (в БД топливо положительное) |
| `gross_profit`, `gross_profit_uber`, `gross_profit_freenow`, `gross_profit_bolt` | DECIMAL(12,2) | `Gross_Profit*` |
| `cash`, `cash_uber`, `cash_freenow`, `cash_bolt` | DECIMAL(12,2) | наличные |
| `cashless`, `cashless_uber`, `cashless_freenow`, `cashless_bolt` | DECIMAL(12,2) | безнал |
| `vat_8`, `vat_8_uber`, `vat_8_freenow`, `vat_8_bolt` | DECIMAL(12,2) | НДС/комиссия |
| `variant_zoho_id` | VARCHAR(32) | Zoho ID варианта |
| `rental_price` | DECIMAL(12,2) | **сумма аренды за период** (`payload.Rental_Price`), а не недельный тариф |
| `partner_services` | DECIMAL(12,2) | `Partner_Services` |
| `commission_percent` | DECIMAL(6,2) | эффективный % (в мульти-варианте — средневзвешенный) |
| `worked_days` | SMALLINT UNSIGNED | число рабочих дней |
| `rental_for_period` | DECIMAL(12,2) | дубль `rental_price` из `components` |
| `mileage_km` | DECIMAL(10,2) | исходный максимум пробега, км |
| `mileage` | INT UNSIGNED | `round(mileage_km)` — значение для Zoho |
| `mileage_penalty` | DECIMAL(12,2) | штраф за пробег (в БД положительный) |
| `payload`, `components`, `sources`, `vehicles` | JSON | полный снимок расчёта |

Уникальный ключ: `(driver_id, period_start_date, period_end_date)`.

#### `driver_platform_ids` (нормализована)

Один водитель может иметь несколько внешних ID платформ. Схема после миграции `2026_10_08_120000_allow_multiple_driver_platform_ids`:

| Поле | Тип | Ключ/индекс |
|---|---|---|
| `id` | BIGINT PK | |
| `zoho_id` | VARCHAR, NOT NULL | индекс `driver_platform_ids_zoho_id_index` |
| `driver_id` | BIGINT NULL | FK → `drivers.id` (`NULL ON DELETE`), индекс |
| `platform` | VARCHAR(16) NOT NULL | `uber` / `bolt` / `freenow` |
| `external_id` | VARCHAR(255) NOT NULL | ID в платформе (для Uber — UUID) |
| `created_at`, `updated_at` | TIMESTAMP | |

Индексы/уникальность:
- `UNIQUE (zoho_id, platform, external_id)` — `driver_platform_ids_identity_unique`;
- индекс `(platform, external_id)` — `driver_platform_ids_lookup_index` (поиск владельца внешнего ID);
- индекс по `zoho_id`.

#### `driver_financial_item_categories` и `driver_financial_items`

`driver_financial_item_categories`:

| Поле | Тип | Комментарий |
|---|---|---|
| `id` | BIGINT PK | |
| `name` | VARCHAR | например `Ведомость`, `ДТП`, `Штраф`, `Премия`, `Пополнение франшизы`, `Внесение наличных` |
| `applicable_type` | VARCHAR(20) | `bonus` / `fine` / `both` |
| `description` | TEXT | |
| `is_active` | BOOLEAN | по умолчанию `1` |
| `is_system` | BOOLEAN default `0` | системная статья; «Ведомость» помечена `is_system = 1`; в коде также защищена по имени (`isProtectedSystem`) |
| `created_at`, `updated_at` | TIMESTAMP | |

`UNIQUE (name, applicable_type)`. Для именованных сумм в ведомости категория должна быть **активной** (`is_active = 1`) и имя сравнивается без учёта регистра после `trim`.

`driver_financial_items`:

| Поле | Тип | Комментарий |
|---|---|---|
| `id` | BIGINT PK | |
| `driver_id` | BIGINT FK | индекс с `accrual_date` |
| `vehicle_id` | BIGINT NULL | |
| `category_id` | BIGINT NULL | FK → категории |
| `subcategory_id`, `responsible_id` | BIGINT NULL | |
| `type` | VARCHAR(20) | `bonus` / `fine` |
| `bonus_subtype` | VARCHAR(20) NULL | `regular` / `correction` |
| `amount` | DECIMAL(12,2) | сумма; может храниться со знаком |
| `comment`, `responsible_name` | | |
| `accrual_date` | DATE | дата начисления; попадание в период по `BETWEEN startDate AND endDate` |
| `meta` | JSON | |

#### `work_variants`, `driver_work_variant_periods`, `work_variant_option_periods`

- `work_variants`: каталог вариантов (`id`, `variant_number`, `rental_price`, `commission_percent`, `apply_partner_services`, `apply_brutto_commission`, `apply_mileage_correction`, `insurance_fund_target`) — денормализованный «сегодняшний» снимок; связан с Zoho через `zoho_work_variants(work_variant_id, zoho_id)`.
- `driver_work_variants`: денормализованный текущий вариант водителя (`driver_id`, `work_variant_id`), используется как фолбэк, если истории периодов нет.
- `driver_work_variant_periods`: история вариантов водителя: `driver_id`, `work_variant_id`, `start_date`, `end_date` (NULL = открыт), `source`, `comment`. Дополнительно содержит **снимок своих условий** на интервал: `rental_price`, `commission_percent`, `apply_partner_services`, `apply_brutto_commission`, `apply_mileage_correction`, `insurance_fund_target` (NULL означает «взять из каталога»).
- `work_variant_option_periods`: история условий каталога по варианту: `work_variant_id`, `start_date` (NOT NULL), `end_date` (NULL = открыт), те же 6 полей условий, `source`, `comment`. Миграция-сид создала для существующих вариантов запись с `start_date = '2018-01-01'`, `end_date = NULL`, `source = 'seed'`.

#### Топливо Orlen + UTA

`orlen_fuel_card_consumptions`:
- `vehicle_id` (nullable), `car_number`, `transaction_date` (DATE), `transaction_at` (DATETIME), `total` (DECIMAL), `payload` (JSON), `transaction_id` (UQ).
- В `payload` Orlen может быть `dateOfTransaction` (Excel serial или строка) и/или `timeOfTransaction`, `time_of_transaction`, `transactionTime`.

`uta_fuel_card_consumptions` (миграция `2026_12_16_100000_create_uta_fuel_tables`):
- `id`, `card_id`, `card_number`, `transaction_key` (UQ), `transaction_date` (DATE), `transaction_at` (DATETIME), `vehicle_id`, `driver_id`, `car_number`, `holder_name`, `registration_raw`, `match_source`, `product`, `quantity`, `unit_price`, `total`, `currency`, `country`, `station`, `station_id`, `payload`.
- Индекс `(vehicle_id, transaction_date)`.
- `uta_fuel_cards`: `id`, `card_number` (UQ), `vehicle_id`, `driver_id`, `car_reg_number`, `holder_name`, `payload`.

#### Календарь и переходы (Car-Fleet/Park)

- `cell_statuses`: `id`, `start_date`, `end_date`, `car_id` (машина), `client_id` (водитель), `category`, `status_id`, `fuel_boundary_at` (DATETIME, добавлено миграцией `2026_10_15_120000_add_fuel_boundary_times`), timestamps.
- `statuses`: `id`, `name`, `category`, `is_transition`.
- `driver_transitions`: `id`, `cell_status_id` (UQ), `driver_id`, `from_car_id`, `to_car_id`, `start_date`, `end_date`, `effective_at` (DATETIME), `departed_at` (DATETIME, добавлено той же миграцией).
- `vehicles`: `id`, `reg_number`, `board_number`, `city`, `country`, `rental_price`, `status`, ...
- `drivers`: `id`, `first_name`, `last_name`, `full_name`, `city`, `country`, `status`, `enable_calendar`, `enable_reports`, ...

#### Сводки платформ (поля, которые реально участвуют)

| Таблица | Поля в расчёте |
|---|---|
| `zoho_uber_summaries` | `driver_id`, `report_type`, `report_start_date`, `report_end_date`, `net_earnings`, `gross_earnings` (только диагностика), `cash_gross_earnings`, `trips_count`, `report_mileage` |
| `zoho_freenow_summaries` | `driver_id`, `report_type`, `report_start_date`, `report_end_date`, `net_earnings`, `gross_earnings`, `cash_gross_earnings`, `payload` (фолбэк для трёх сумм), `trips_count`, `report_mileage` |
| `zoho_bolt_secret_summaries` | `driver_id`, `report_type`, `report_start_date`, `report_end_date`, `net_earnings`, `gross_earnings`, `collected_cash`, `trips_count`, `report_mileage` |

> Для `zoho_bolt_secret_summaries` наличка берётся из `collected_cash`, а не из `cash_gross_earnings`. `gross_earnings` Bolt/FreeNow идёт только в `gross_earning_*` (база для 1% брутто), но не в `Gross_Profit_*`.

## Входные суммы по платформам

Все запросы ниже используют MySQL-переменные периода. Для проверки замените `@driver_id`, `@start`, `@end`.

```sql
SET @driver_id = 123;
SET @start = '2026-06-01';
SET @end   = '2026-06-07';
```

### Uber

Из `zoho_uber_summaries` берутся все строки водителя с `report_type = 'Еженедельный'`, `report_start_date = @start`, `report_end_date = @end + 1 день`.

| Показатель | Формула |
|---|---|
| `uberNet` | `SUM(net_earnings)` по всем строкам |
| `uberCash` | `ABS(SUM(cash_gross_earnings))` |
| `cashlessUber` | `ROUND(uberNet, 2)` |
| `uberGross` / `Gross_Profit_Uber` | `ROUND(uberCash + cashlessUber, 2)` |
| `gross_earning_uber` | `SUM(uber_payments.income_fee)` за `period_start_date = @start`, `period_end_date = @end + 1` по правилам сопоставления Uber (ниже) |
| `Trips_Uber` | `SUM(trips_count)` |
| `uberMileage` | `MAX(report_mileage)` |

> `zoho_uber_summaries.gross_earnings` в расчёт `Gross_Profit_Uber` **не входит** (он остаётся только в `components.uber.gross_from_table` для диагностики). Для `Gross_Profit_Uber` используется `Cash_Uber + net_earnings`; для `gross_earning_uber` — `income_fee` из `uber_payments`.

```sql
SELECT
    COALESCE(SUM(net_earnings), 0)          AS uber_net,
    ABS(COALESCE(SUM(cash_gross_earnings), 0)) AS uber_cash,
    COALESCE(SUM(trips_count), 0)           AS trips_uber,
    COALESCE(MAX(report_mileage), 0)        AS uber_mileage,
    ROUND(ABS(COALESCE(SUM(cash_gross_earnings), 0))
          + ROUND(COALESCE(SUM(net_earnings), 0), 2), 2) AS gross_profit_uber,
    ROUND(COALESCE(SUM(net_earnings), 0), 2) AS cashless_uber
FROM zoho_uber_summaries
WHERE driver_id = @driver_id
  AND report_type = 'Еженедельный'
  AND report_start_date = @start
  AND report_end_date = DATE_ADD(@end, INTERVAL 1 DAY);
```

### Сопоставление `uber_payments` для `gross_earning_uber`

`income_fee` суммируется по платежам, у которых совпал период `[@start, @end+1]`, и платеж относится к водителю. Платеж считается «своим», если выполнено одно из условий:

1. `uber_payments.driver_id = driver_id` водителя.
2. `driver_uuid` входит в набор UUID водителя:
   - `uber_drivers.driver_uuid` при `uber_drivers.driver_id = driver_id`;
   - `uber_payments.driver_uuid` при `uber_payments.driver_id = driver_id`;
   - `driver_platform_ids.external_id` при `platform = 'uber'` и `driver_id` водителя.
3. Совпало имя, **и при этом** платёж не назначен другому водителю (`driver_id IS NULL` или равен этому водителю), а его `driver_uuid` не принадлежит другому водителю (UUID не числится в `uber_drivers`/`driver_platform_ids` за другим `driver_id`). Варианты сравнения имён в коде (всё в lowercase, trim):
   - первое слово `first_name` платежа = первому слову имени водителя и `last_name` платежа = `last_name` водителя;
   - `driver_first_name = first_name` и `driver_last_name = last_name`;
   - `driver_first_name` и `driver_last_name` совпали в обратном порядке (`last`, `first`);
   - `driver_first_name` платежа = `last_name` водителя и `driver_last_name` платежа = первому слову имени водителя;
   - полное имя платежа (`driver_first_name + ' ' + driver_last_name`) совпало с `drivers.full_name` или с перевёрнутым `full_name` (последнее слово в начало).
   Если имя водителя не заполнено, код умеет собрать `first_name`/`last_name` из `drivers.full_name`.

Упрощённый рабочий SQL для основного случая (совпадение по `driver_id`/UUID и точное имя; для полной сверки смотрите `sumUberIncomeFeeForDriver()`):

```sql
SELECT COALESCE(SUM(up.income_fee), 0) AS gross_earning_uber
FROM uber_payments up
WHERE up.period_start_date = @start
  AND up.period_end_date = DATE_ADD(@end, INTERVAL 1 DAY)
  AND (
      up.driver_id = @driver_id
      OR up.driver_uuid IN (
          SELECT ud.driver_uuid
          FROM uber_drivers ud
          WHERE ud.driver_id = @driver_id AND ud.driver_uuid IS NOT NULL
          UNION
          SELECT up2.driver_uuid
          FROM uber_payments up2
          WHERE up2.driver_id = @driver_id AND up2.driver_uuid IS NOT NULL
          UNION
          SELECT dpi.external_id
          FROM driver_platform_ids dpi
          WHERE dpi.platform = 'uber' AND dpi.driver_id = @driver_id
      )
  );
```

Имена и «чужие» UUID проверяются в PHP при загрузке `DriverProfitCalcScope`: если UUID в `driver_platform_ids`/`uber_drivers` принадлежит другому водителю, платёж с этим UUID не будет присвоен по имени.

### FreeNow

Берутся строки `zoho_freenow_summaries` водителя с `report_type = 'Еженедельный'`, `report_start_date = @start`, `report_end_date = @end`.

| Показатель | Формула |
|---|---|
| `freenowNet` | `SUM(COALESCE(net_earnings, payload['net_earnings']))` |
| `grossEarningFreenow` / `gross_earning_freenow` | `SUM(COALESCE(gross_earnings, payload['gross_earnings']))` |
| `freenowCash` / `Cash_Freenow` | `ABS(SUM(COALESCE(cash_gross_earnings, payload['cash_gross_earnings'])))` |
| `freenowGross` / `Gross_Profit_Freenow` | `freenowNet` (не `gross_earnings`!) |
| `cashlessFreenow` | `MAX(0, ROUND(freenowGross - freenowCash, 2))` |
| `Trips_Freenow` | `SUM(trips_count)` |
| `freenowMileage` | `MAX(report_mileage)` |

В PHP значения из `payload` подставляются только если колонка `NULL` (или отсутствует). В SQL `COALESCE` по JSON— приближение; если в `payload` строка с числом, `CAST(JSON_UNQUOTE(...) AS DECIMAL(12,2))` её приведёт.

```sql
SELECT
    COALESCE(SUM(COALESCE(net_earnings,
        CAST(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.net_earnings')) AS DECIMAL(12,2)), 0)), 0) AS freenow_net,
    COALESCE(SUM(COALESCE(gross_earnings,
        CAST(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.gross_earnings')) AS DECIMAL(12,2)), 0)), 0) AS gross_earning_freenow,
    ABS(COALESCE(SUM(COALESCE(cash_gross_earnings,
        CAST(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.cash_gross_earnings')) AS DECIMAL(12,2)), 0)), 0)) AS freenow_cash,
    COALESCE(SUM(trips_count), 0) AS trips_freenow,
    COALESCE(MAX(report_mileage), 0) AS freenow_mileage
FROM zoho_freenow_summaries
WHERE driver_id = @driver_id
  AND report_type = 'Еженедельный'
  AND report_start_date = @start
  AND report_end_date = @end;
```

### Bolt

Берутся строки `zoho_bolt_secret_summaries` водителя с `report_type = 'Еженедельный'`, `report_start_date = @start`, `report_end_date = @end`.

| Показатель | Формула |
|---|---|
| `boltNet` | `SUM(net_earnings)` |
| `grossEarningBolt` / `gross_earning_bolt` | `SUM(gross_earnings)` |
| `boltCash` / `Cash_Bolt` | `ABS(SUM(collected_cash))` |
| `boltGross` / `Gross_Profit_Bolt` | `boltNet` |
| `cashlessBolt` | `MAX(0, ROUND(boltGross - boltCash, 2))` |
| `Trips_Bolt` | `SUM(trips_count)` |
| `boltMileage` | `MAX(report_mileage)` |

```sql
SELECT
    COALESCE(SUM(net_earnings), 0)      AS bolt_net,
    COALESCE(SUM(gross_earnings), 0)    AS gross_earning_bolt,
    ABS(COALESCE(SUM(collected_cash), 0)) AS bolt_cash,
    COALESCE(SUM(trips_count), 0)       AS trips_bolt,
    COALESCE(MAX(report_mileage), 0)    AS bolt_mileage
FROM zoho_bolt_secret_summaries
WHERE driver_id = @driver_id
  AND report_type = 'Еженедельный'
  AND report_start_date = @start
  AND report_end_date = @end;
```

### Общие итоги по платформам

```text
uberGross        = round(uberCash + round(uberNet, 2), 2)
freenowGross     = freenowNet
boltGross        = boltNet
salaryGross      = uberGross + freenowGross + boltGross
grossEarningTotal = grossEarningUber + grossEarningFreenow + grossEarningBolt

cash             = uberCash + boltCash + freenowCash
cashlessUber     = round(uberNet, 2)
cashlessBolt     = max(0, round(boltGross - boltCash, 2))
cashlessFreenow  = max(0, round(freenowGross - freenowCash, 2))
cashless         = round(cashlessUber + cashlessBolt + cashlessFreenow, 2)

mileageKm        = max(uberMileage, freenowMileage, boltMileage)
Trips_*          = суммы trips_count по каждой сводке
tripsTotal       = Trips_Uber + Trips_Bolt + Trips_Freenow
```

Важные следствия:
- `gross_earning_uber` — это **не** `Gross_Profit_Uber`: первое считается по `income_fee` из `uber_payments` и используется только как база для 1% брутто, второе — по `net_earnings`/`cash_gross_earnings` из сводок.
- `gross_earning_*` у FreeNow/Bolt (`gross_earnings`) также используется только для 1% брутто; в `Gross_Profit_*` этих платформ идёт `net_earnings`.
- `Cash_*` всегда положительный: минус в `cash_gross_earnings`/`collected_cash` погашается через `ABS(SUM(...))`.
- `Mileage` в `payload` = `round(mileageKm)` (целое), а в `mileage_km` и `components.mileage_km` — исходное дробное значение.

---

## Рабочие дни, машины, вариант и условия

### Рабочие дни (`worked_days`) и рабочие даты

`worked_days` считается **только по ячейкам календаря** `cell_statuses` + `statuses`:

Условия строки:
- `cell_statuses.category = 'drivers'` и `statuses.category = 'drivers'`;
- `cell_statuses.client_id = driver_id`;
- `cell_statuses.start_date <= endDate` и `cell_statuses.end_date >= startDate`;
- статус не переход: `COALESCE(statuses.is_transition, 0) <> 1`;
- нормализованное имя статуса (`LOWER(TRIM(name))`) входит в список рабочих:
  `'о'`, `'o'`, `'0'`, `'работает'`, `'робота'`, `'працює'`, `'працюе'`, `'work'`, `'working'`.

Далее интервалы ячеек обрезаются границами периода, включительно, и объединяются (пересечения и смежные дни не удваивают день). `worked_days` = число уникальных дней в объединённых интервалах. Рабочие даты (`workedDates`) — список этих дат, он же используется для мульти-варианта.

Если ячеек нет или в них нет рабочих статусов — `worked_days = 0`, `applyWorkCharges = false`, и **все рабочие удержания/начисления обнуляются**: `VAT_8* = 0`, `Rental_Price = 0`, `Partner_Services = 0`, `Commission_Brutto = 0`, `Mileage_Penalty = 0`.

```sql
-- Рабочие дни водителя за период (упрощённо: считаем уникальные даты через рекурсию)
WITH RECURSIVE dates AS (
    SELECT @start AS d
    UNION ALL
    SELECT DATE_ADD(d, INTERVAL 1 DAY) FROM dates WHERE d < @end
),
worked AS (
    SELECT DISTINCT dates.d
    FROM dates
    JOIN cell_statuses cs
      ON cs.client_id = @driver_id
     AND cs.category = 'drivers'
     AND cs.start_date <= dates.d
     AND cs.end_date >= dates.d
    JOIN statuses s ON s.id = cs.status_id AND s.category = 'drivers'
    WHERE COALESCE(s.is_transition, 0) <> 1
      AND LOWER(TRIM(s.name)) IN
          ('о','o','0','работает','робота','працює','працюе','work','working')
)
SELECT COUNT(*) AS worked_days FROM worked;
```

> Список статусов в SQL должен совпадать с кодом байт-в-байт (кириллица/латиница: `'о'` и `'o'` — разные символы, оба есть в списке).

### Машины периода и основная машина

Машины, участвующие в расчёте топлива и аренды/города:

1. Из `driver_vehicle_usage_periods` — все `vehicle_id`, у которых интервал пересекает период:
   `started_at < endDate + 1 day 00:00:00` И (`ended_at IS NULL` OR `ended_at > startDate 00:00:00`).
2. Плюс машины из **рабочих** ячеек календаря за период (`cell_statuses.car_id IS NOT NULL` + рабочее имя статуса и `is_transition <> 1`, см. выше).
3. Если оба источника пусты — фолбэк по `driver_vehicle_assignments`: берутся назначения с `created_at <= endDate 23:59:59`; добавляется последнее назначение до `startDate` и все назначения внутри периода (`created_at BETWEEN startDate 00:00:00 AND endDate 23:59:59`).

```sql
-- Машины периода: usage + рабочие ячейки календаря
SELECT DISTINCT vehicle_id
FROM (
    SELECT vehicle_id
    FROM driver_vehicle_usage_periods
    WHERE driver_id = @driver_id
      AND started_at < DATE_ADD(@end, INTERVAL 1 DAY)
      AND (ended_at IS NULL OR ended_at > @start)

    UNION

    SELECT cs.car_id AS vehicle_id
    FROM cell_statuses cs
    JOIN statuses s ON s.id = cs.status_id AND s.category = 'drivers'
    WHERE cs.client_id = @driver_id
      AND cs.category = 'drivers'
      AND cs.car_id IS NOT NULL
      AND cs.start_date <= @end
      AND cs.end_date >= @start
      AND COALESCE(s.is_transition, 0) <> 1
      AND LOWER(TRIM(s.name)) IN
          ('о','o','0','работает','робота','працює','працюе','work','working')
) v
WHERE vehicle_id IS NOT NULL;
```

**Основная машина (`primaryVehicle`)** нужна для тарифа аренды (если у варианта нет своей цены), города партнёрских услуг и фолбэка:
- ищем в `driver_vehicle_usage_periods` строку, покрывающую конец периода: `started_at < endExclusive` (`endDate + 1 day 00:00:00`) И (`ended_at IS NULL` OR `ended_at >= endExclusive`); сортировка `started_at DESC, id DESC`, берём первую;
- если такой нет — последнее назначение `driver_vehicle_assignments` с `created_at <= endDate 23:59:59` по `created_at DESC`.

```sql
-- Основная машина по usage на конец периода
SELECT vehicle_id
FROM driver_vehicle_usage_periods
WHERE driver_id = @driver_id
  AND started_at < DATE_ADD(@end, INTERVAL 1 DAY)
  AND (ended_at IS NULL OR ended_at >= DATE_ADD(@end, INTERVAL 1 DAY))
ORDER BY started_at DESC, id DESC
LIMIT 1;
```

### Вариант водителя и его условия

Есть два уровня истории:
1. **Интервал варианта водителя** — `driver_work_variant_periods`: какой вариант работал с `start_date` по `end_date`.
2. **Условия варианта из каталога** — `work_variant_option_periods`: аренда, процент, флаги, цель фонда на даты.

Плюс у интервала водителя есть собственные снимки условий (`driver_work_variant_periods.rental_price`, `commission_percent`, `apply_partner_services`, `apply_brutto_commission`, `apply_mileage_correction`, `insurance_fund_target`). Они имеют приоритет: **своё непустое значение интервала не затирается каталогом**, даже если это `0` или `false`. Каталог заполняет только `NULL`-поля.

#### Выбор варианта на период

- Берутся все `driver_work_variant_periods` водителя, пересекающие `[startDate, endDate]`:
  `start_date <= endDate` И (`end_date IS NULL` OR `end_date >= startDate`).
- Для каждого интервала считается перекрытие с периодом:
  `from = max(period.start_date, startDate)`, `to = min(period.end_date ?? endDate, endDate)`, `days = to - from + 1`.
- Побеждает интервал с **максимальным числом дней перекрытия**. При равенстве побеждает **более поздний** (в коде идёт сортировка по `start_date`, условие `>=`; то есть последний из отсортированных с тем же числом дней; для `getVariantOnDate` — `ORDER BY start_date DESC, id DESC`).
- Если истории по периоду нет — фолбэк на текущий вариант из `driver_work_variants` (join `work_variants`, при наличии `zoho_work_variants`).

```sql
-- Вариант с максимальным перекрытием периода (при равенстве — более поздний start_date/id)
SELECT
    p.id AS period_id,
    p.driver_id,
    p.work_variant_id,
    wv.variant_number,
    zwv.zoho_id,
    p.start_date,
    p.end_date,
    DATEDIFF(
        LEAST(COALESCE(p.end_date, @end), @end),
        GREATEST(p.start_date, @start)
    ) + 1 AS overlap_days
FROM driver_work_variant_periods p
JOIN work_variants wv ON wv.id = p.work_variant_id
LEFT JOIN zoho_work_variants zwv ON zwv.work_variant_id = wv.id
WHERE p.driver_id = @driver_id
  AND p.start_date <= @end
  AND (p.end_date IS NULL OR p.end_date >= @start)
ORDER BY overlap_days DESC, p.start_date DESC, p.id DESC
LIMIT 1;
```

#### Выбор условий каталога и наложение на интервал

После выбора интервала варианта:

1. Для `work_variant_id` ищутся строки `work_variant_option_periods`, пересекающие **период расчёта** `[startDate, endDate]` (для обычного расчёта — весь период ведомости; для куска мульти-варианта — границы куска `[from, to]`):
   `start_date <= endDate` И (`end_date IS NULL` OR `end_date >= startDate`).
2. Побеждает строка с максимальным перекрытием; при равенстве — более поздняя (сортировка по `start_date`, `>=`).
3. Из неё берутся 6 полей условий. Если в строке `driver_work_variant_periods` поле `own_*` не NULL — остаётся своё, иначе подставляется значение каталога. Если подходящей строки каталога нет — остаются значения из выбранного интервала/каталога `work_variants`.

Значения по умолчанию, если поле нигде не заполнено:
- `rental_price = 0`
- `commission_percent = 0`
- `apply_partner_services = true`
- `apply_brutto_commission = false`
- `apply_mileage_correction = true`
- `insurance_fund_target = 0`

```sql
-- Условия каталога за период (для варианта @variant_id)
SELECT *
FROM work_variant_option_periods
WHERE work_variant_id = @variant_id
  AND start_date <= @end
  AND (end_date IS NULL OR end_date >= @start)
ORDER BY (DATEDIFF(LEAST(COALESCE(end_date, @end), @end),
                   GREATEST(start_date, @start)) + 1) DESC,
         start_date DESC, id DESC
LIMIT 1;
```

Для полного расчёта используйте `COALESCE(p.rental_price, catalog.rental_price, wv.rental_price, 0)` и аналогично для остальных 5 полей. Важно: `0` — это валидное значение и оно не должно заменяться каталогом, поэтому в PHP проверяется именно `own_* !== null`, а не `empty()`.

### Аренда

- Если вариант найден — недельная ставка аренды берётся из `workVariant.rental_price` (после наложения условий каталога), источник `work_variant`.
- Если варианта нет — из `vehicles.rental_price` основной машины, источник `vehicle`.
- Если нет ни того, ни другого — `0`.

```text
rentalPerDay    = rental > 0 ? rental / 7 : 0
rentalForPeriod = applyWorkCharges ? round(workedDays * rentalPerDay, 2) : 0
```

В `payload`:
- `Rental_Price = round(rentalForPeriod, 2)` — сумма аренды за период;
- в `components`: `rental_weekly` — недельная ставка (в мульти-варианте — средневзвешенная), `rental_per_day`, `rental_for_period`, `rental_source`.
- В БД колонка `zoho_driver_profit_reports.rental_price` = `payload.Rental_Price` (то есть **за период**), а `rental_for_period` = `components.rental_for_period` (то же значение).

### Партнёрские услуги (`Partner_Services`)

Условия начисления (для обычного варианта):

```text
applyPartnerServices = applyWorkCharges
    && applyPartnerServicesFlag
    && round(salaryGross, 2) > 0
    && tripsTotal > 0
```

Если условие выполнено:

```text
partnerFee = isLodz(city) ? 45.00 : 165.00
```

Город берётся так: `drivers.city`, если он непустой; иначе `primaryVehicle.city`; иначе пусто (не Лодзь). `isLodz(city)`:
- после `trim` и приведения к lower: если строка содержит кириллическое `лодз` — `true`;
- иначе нормализуются польские диакритики (`ł→l`, `ą→a`, `ć→c`, `ę→e`, `ń→n`, `ó→o`, `ś→s`, `ź→z`, `ż→z`), всё не-alphanumeric заменяется на пробел; если среди токенов есть ровно `lodz` — `true`.

Если условие не выполнено, `Partner_Services = 0`; в `components.partner_services_skip_reason` пишется причина: `flag_off`, `no_worked_days`, `no_earnings`, `no_trips`.

### 1% брутто (`Commission_Brutto`)

```text
applyBruttoCommission = applyWorkCharges
    && applyBruttoCommissionFlag
    && isLodz(city)

bruttoCommission = applyBruttoCommission
    ? round(grossEarningTotal * 0.01, 2)
    : 0
```

`grossEarningTotal = gross_earning_uber + gross_earning_freenow + gross_earning_bolt` (см. раздел 4: это `income_fee` Uber + `gross_earnings` FreeNow/Bolt). Комиссия **не входит в `Salary`**, но входит в `Total`. В `payload` поле называется `Commission_Brutto`; отдельной плоской колонки в `zoho_driver_profit_reports` нет — значение есть в JSON `payload` и в `components`.

### Штраф за пробег (`Mileage_Penalty`)

Берётся максимум `report_mileage` из трёх сводок: `max(uberMileage, freenowMileage, boltMileage)`.

```text
if mileageKm <= 2500:
    mileageFee = 0
else:
    ratio   = (mileageKm - 2500) / 500
    nearest = round(ratio)                    // целое, половина от нуля
    blocks  = (abs(ratio - nearest) < 1e-8)   // это точное целое число?
              ? nearest
              : ceil(ratio)
    blocks  = max(1, blocks)
    mileageFee = blocks * 100
```

В ведомость начисляется только при `applyWorkCharges && applyMileageCorrectionFlag`; иначе `0`.

Примеры границы:
- 2500 км → 0
- 2500.01–3000 км → 100 (ratio 0…1, ceil = 1; ровно 3000 → ratio 1.0, nearest=1 → 100)
- 3000.01–3500 км → 200 (ровно 3500 → 200)
- 2800 км → `(300/500)=0.6` → `ceil=1` → 100
- 3250 км → `ratio=1.5`, `nearest=2` (PHP round half up), не точное целое? `abs(1.5-2)=0.5` → `ceil(1.5)=2` → 200. Граница 3250 не является «точным целым блоком», поэтому ceil даёт 2; ровно 3000/3500 — точное целое и даёт 1/2. Фактически для кратных 500 км значение совпадает с ближайшим целым.

В `payload`: `Mileage = round(mileageKm)` (целое), `Mileage_Penalty = round(mileageFee, 2)` (положительное число в БД; в Zoho отправляется отрицательным).

### НДС / комиссия (`VAT_8*`)

Только при `applyWorkCharges`:

```text
vat         = round(salaryGross      * commissionPercent / 100, 2)
vatUber     = round(uberGross        * commissionPercent / 100, 2)
vatFreenow  = round(freenowGross     * commissionPercent / 100, 2)
vatBolt     = round(boltGross        * commissionPercent / 100, 2)
```

Иначе все четыре = `0`. `commissionPercent` — эффективный процент варианта (в мульти-варианте — средневзвешенный по рабочим дням, см. раздел 7).

## Формулы ведомости

### Итоговые формулы

После расчёта входных сумм, рабочих дней, варианта и топлива:

```text
salary = round(salaryGross - rentalForPeriod - partnerFee - vat, 2)

total  = round(salaryGross
               - cash
               - vat
               - bruttoCommission
               - rentalForPeriod
               - fuel
               - mileageFee
               - partnerFee, 2)
```

Где:
- `salaryGross = uberGross + freenowGross + boltGross` (в PHP `freenowGross`/`boltGross` — это `freenowNet`/`boltNet`; итоговое поле округляется до 2 знаков при записи);
- `vat` — общий НДС/комиссия (`VAT_8`), не путать с `VAT_8_*` по платформам;
- `rentalForPeriod` — `Rental_Price`;
- `partnerFee` — `Partner_Services`;
- `bruttoCommission` — `Commission_Brutto` (в `payload` его нет в виде отдельной колонки БД, но есть в JSON и `components`);
- `mileageFee` — `Mileage_Penalty`;
- `fuel` — `Fuel` = `Orlen + UTA` (с учётом деления между водителями, см. раздел 8).

### Все поля `payload` и соответствующие колонки БД

| `payload` (Zoho `Client_Reports`) | Колонка `zoho_driver_profit_reports` | Как получается |
|---|---|---|
| `Driver` | `driver_zoho_id` | Zoho ID водителя |
| `Name` | `name` | `full_name` (или `first_name last_name`) + `' '` + `dd.mm–dd.mm` |
| `City` | — | `drivers.city`, иначе `primaryVehicle.city` |
| `Period` | `period` | `startDate - endDate` |
| `Start_Date`, `End_Date` | `period_start_date`, `period_end_date` | параметры периода |
| `Week_Number` | — | ISO-неделя от `startDate` |
| `Salary` | `salary` | формула выше |
| `Fuel` | `fuel` | `round(fuel, 2)`, положительное в БД |
| `Total` | `total` | формула выше |
| `gross_earning` | — | `gross_earning_uber + gross_earning_freenow + gross_earning_bolt`, round 2 |
| `gross_earning_uber` | — | `SUM(uber_payments.income_fee)` по правилам Uber |
| `gross_earning_freenow` | — | `SUM(zoho_freenow_summaries.gross_earnings)` (фолбэк из `payload`) |
| `gross_earning_bolt` | — | `SUM(zoho_bolt_secret_summaries.gross_earnings)` |
| `Gross_Profit` | `gross_profit` | `round(salaryGross, 2)` |
| `Gross_Profit_Uber` | `gross_profit_uber` | `round(uberGross, 2)` |
| `Gross_Profit_Freenow` | `gross_profit_freenow` | `round(freenowGross, 2)` |
| `Gross_Profit_Bolt` | `gross_profit_bolt` | `round(boltGross, 2)` |
| `Cash` | `cash` | `uberCash + boltCash + freenowCash`, round 2 |
| `Cash_Uber`, `Cash_Freenow`, `Cash_Bolt` | `cash_uber`, `cash_freenow`, `cash_bolt` | `ABS(SUM(...))` по каждой платформе, round 2 |
| `Cash_Flow` | — (в `payload`/`components`) | см. раздел 9 |
| `Traffic_Accident` | — (в `payload`/`components`) | сумма проводок категории «ДТП» за период |
| `Franchise_Expansion` | — | сумма проводок категории «Пополнение франшизы» |
| `Award` | — | сумма проводок категории «Премия» |
| `Fines` | — | сумма проводок категории «Штраф» |
| `Cash_Deposit` | — | сумма проводок категории «Внесение наличных» |
| `cashless` | `cashless` | `round(cashlessUber + cashlessBolt + cashlessFreenow, 2)` |
| `cashless_uber` | `cashless_uber` | `round(uberNet, 2)` |
| `cashless_bolt` | `cashless_bolt` | `max(0, round(boltGross - boltCash, 2))` |
| `cashless_freenow` | `cashless_freenow` | `max(0, round(freenowGross - freenowCash, 2))` |
| `VAT_8` | `vat_8` | `round(salaryGross * commissionPercent / 100, 2)` при worked_days > 0 |
| `VAT_8_Uber` | `vat_8_uber` | `round(uberGross * commissionPercent / 100, 2)` |
| `VAT_8_Freenow` | `vat_8_freenow` | `round(freenowGross * commissionPercent / 100, 2)` |
| `VAT_8_Bolt` | `vat_8_bolt` | `round(boltGross * commissionPercent / 100, 2)` |
| `Commission_Brutto` | — (в `payload` и `components`) | 1% от `grossEarningTotal` при условиях Лодзи (см. раздел 5/7) |
| `Trips_Uber`, `Trips_Bolt`, `Trips_Freenow` | — | суммы `trips_count` из сводок |
| `Variant` | `variant_zoho_id` | Zoho ID выбранного варианта (или null) |
| `Multiple_Commission` | — | `true`, если в периоде >= 2 пересекающихся интервалов варианта |
| `Option_Details` | — | строка по кускам вариантов; null, если не мульти-вариант |
| `Rental_Price` | `rental_price` | `round(rentalForPeriod, 2)` — сумма аренды за период |
| `Partner_Services` | `partner_services` | `round(partnerFee, 2)` |
| `Mileage` | `mileage` | `round(mileageKm)` (целое) |
| `Mileage_Penalty` | `mileage_penalty` | `round(mileageFee, 2)`, положительное в БД |
| `Orlen` | — (в `payload` только если != 0) | сумма топлива Orlen, положительная в БД |
| `UTA` | — (в `payload` только если != 0) | сумма топлива UTA, положительная в БД |
| `previous_balance` | — | `prev.balance ?? prev.salary`, если есть предыдущая ведомость |
| `Actually_issued`, `Actually_Issued` | `actually_issued` | сумма проводок «Ведомость» за текущий период |
| `statement` | — (в `payload`) | `-abs(сумма «Ведомость» предыдущей ведомости)`, либо null |
| `insurance_fund` | — (в `payload`) | остаток фонда после сохранения ведомости (из Zoho CRM) |
| `work_days` | — (в `payload`) | `worked_days`, если он есть в `components` |

В `components` дополнительно хранятся: `net_profit_base`, `uber`, `freenow`, `bolt`, `cash_total`, `cashless_total`, `cash_flow`, `accident_amount`, `franchise_replenishment`, `award`, `fines`, `cash_deposit`, `trips_*`, `weekly_earnings`, `gross_earning*`, `fuel`, `fuel_orlen`, `fuel_uta`, `mileage_km`, `mileage_fee`, `partner_fee`, `partner_city_source`, `partner_city_value`, `partner_services_skip_reason`, `apply_*` флаги, `is_lodz`, `brutto_commission_percent`, `brutto_commission`, `insurance_fund_target/fact/delta/action/hint`, `multiple_commission`, `option_details`, `variant_slices`, `commission_percent`, `vat_amount`, `rental_weekly`, `rental_source`, `worked_days`, `rental_per_day`, `rental_for_period`, `salary`, `total`, а также служебные `insurance_*`.

### Пример расчёта за неделю

Исходные данные:
- Uber: `net_earnings = 1000`, `cash_gross_earnings = 200`, `income_fee` по платежам = 1300.
- FreeNow: `net_earnings = 500`, `cash_gross_earnings = 100`, `gross_earnings = 550`.
- Bolt: `net_earnings = 300`, `collected_cash = 50`, `gross_earnings = 350`.
- `worked_days = 5`, вариант в Лодзи: аренда 2100/нед, комиссия 10%, `apply_partner_services = true`, `apply_brutto_commission = true`, `apply_mileage_correction = true`.
- Всего поездок `tripsTotal = 42`, пробег `mileageKm = 2800`.
- Топливо: `Orlen = 300`, `UTA = 100`, итого `Fuel = 400`.

Расчёт:

```text
uberCash        = 200
uberGross       = round(200 + round(1000,2), 2) = 1200
freenowGross    = 500
boltGross       = 300
salaryGross     = 1200 + 500 + 300 = 2000

cash            = 200 + 50 + 100 = 350
cashlessUber    = 1000
cashlessBolt    = max(0, 300 - 50) = 250
cashlessFreenow = max(0, 500 - 100) = 400
cashless        = 1650

grossEarningTotal = 1300 + 550 + 350 = 2200

rentalPerDay    = 2100 / 7 = 300
rentalForPeriod = round(5 * 300, 2) = 1500

vat         = round(2000 * 10 / 100, 2) = 200
vatUber     = round(1200 * 10 / 100, 2) = 120
vatFreenow  = round(500 * 10 / 100, 2) = 50
vatBolt     = round(300 * 10 / 100, 2) = 30

partnerFee      = 45            (Лодзь, worked>0, salaryGross>0, trips>0)
bruttoCommission = round(2200 * 1 / 100, 2) = 22

mileageKm = 2800 > 2500
ratio = (2800 - 2500) / 500 = 0.6
nearest = round(0.6) = 1, 0.6 не целое -> ceil(0.6) = 1
mileageFee = 1 * 100 = 100

salary = round(2000 - 1500 - 45 - 200, 2) = 255
total  = round(2000 - 350 - 200 - 22 - 1500 - 400 - 100 - 45, 2) = -617
```

Проверка: `Salary - Total = 255 - (-617) = 872`; `Cash + Commission_Brutto + Fuel + Mileage_Penalty = 350 + 22 + 400 + 100 = 872`.

---

## Неделя с несколькими вариантами

### Когда включается

В `weekVariantSlices()` берутся все `driver_work_variant_periods` водителя, пересекающие `[startDate, endDate]`, обрезаются по границам недели (для открытого `end_date` конец = `endDate`). Если после обрезки получилось **>= 2** куска, включается мульти-вариационный расчёт:

```text
Multiple_Commission = true
Option_Details = "Вариант A работал с 01.06.2026 по 02.06.2026, Вариант B работал с 03.06.2026 по 05.06.2026"
```

Для каждого куска `[from, to]` условия варианта (`rental_price`, `commission_percent`, 3 флага, `insurance_fund_target`) резолвятся заново через `WorkVariantOptionHistoryService::applyToVariant(clone $row, $from, $to)` — то есть по каталогу `work_variant_option_periods` на даты куска, с приоритетом собственных `own_*` полей интервала водителя.

`Variant` / `variant_zoho_id` при этом всё равно один — вариант, выбранный для периода по максимальному перекрытию (раздел 5). Список кусков и их параметры лежат в `components.variant_slices`.

### Распределение рабочих дней по кускам

`workedDates` — список рабочих дат недели (см. раздел 5). Для каждой даты находится последний подходящий кусок (`date >= from && date <= to`), и его счётчик `days_i` увеличивается. `worked_days` = число рабочих дат (то же значение, что и раньше).

Важно: если рабочие даты не попали ни в один кусок (дырка в истории вариантов), `worked_days` всё равно считает их по `workedDates`, но в `dayCounts` они не попадут; доли по кускам в сумме будут меньше 1. На практике интервалы вариантов должны покрывать период.

### Формулы мульти-варианта

Для кусков `i = 1..k` с числом рабочих дней `days_i`, ставкой `price_i`, процентом `pct_i`, целью фонда `target_i`, флагами `partner_i`, `brutto_i`, `mileage_i`:

```text
rentalRaw        = Σ (days_i * price_i / 7)
rental_for_period = round(rentalRaw, 2)

rental_weekly    = worked_days > 0 ? round(Σ (days_i * price_i) / worked_days, 2) : 0
commission_percent = worked_days > 0 ? round(Σ (days_i * pct_i) / worked_days, 2) : 0

vat_uber_raw     = Σ (uberGross    * (days_i / worked_days) * (pct_i / 100))
vat_freenow_raw  = Σ (freenowGross * (days_i / worked_days) * (pct_i / 100))
vat_bolt_raw     = Σ (boltGross    * (days_i / worked_days) * (pct_i / 100))
vat_raw          = Σ (salaryGross  * (days_i / worked_days) * (pct_i / 100))

vat_uber         = round(vat_uber_raw, 2)
vat_freenow      = round(vat_freenow_raw, 2)
vat_bolt         = round(vat_bolt_raw, 2)
vat              = round(vat_raw, 2)

partner_days     = Σ days_i, где partner_i = true
brutto_days      = Σ days_i, где brutto_i = true
mileage_days     = Σ days_i, где mileage_i = true

insurance_fund_target = worked_days > 0
    ? round(Σ (days_i * target_i) / worked_days, 2)
    : 0
```

Обратите внимание: НДС по платформам округляется **один раз после суммирования долей**, а не по каждому куску. `commission_percent` в БД/`payload` — это уже средневзвешенный процент (для справки), а расчёт `VAT_8` в мульти-варианте идёт по `pct_i` каждого куска, а не по средневзвешенному.

После этого флаги и суммы за период пересчитываются с учётом долей дней:

```text
applyPartnerServicesFlag = partner_days > 0
applyBruttoCommissionFlag = brutto_days > 0
applyMileageCorrectionFlag = mileage_days > 0

applyPartnerServices = partner_days > 0 && salaryGross > 0 && tripsTotal > 0
partnerFee = applyPartnerServices
    ? round(getPartnerFeeByCity(city) * partner_days / worked_days, 2)
    : 0

applyBruttoCommission = brutto_days > 0 && isLodz
bruttoCommission = applyBruttoCommission
    ? round(grossEarningTotal * 1% * brutto_days / worked_days, 2)
    : 0

mileageFee = mileage_days > 0
    ? round(calculateMileageFee(mileageKm) * mileage_days / worked_days, 2)
    : 0
```

Для партнёрских услуг и 1% брутто флаг «хоть один день с флагом» работает как условие входа, а сумма масштабируется на долю дней с флагом. Для пробега базовая сумма штрафа считается по общему `mileageKm` недели и умножается на долю `mileage_days / worked_days`.

`Salary` и `Total` считаются по тем же итоговым формулам, но с новыми `vat`, `rentalForPeriod`, `partnerFee`, `bruttoCommission`, `mileageFee`. Если `worked_days = 0`, блок применения рабочих удержаний не срабатывает; `applyWorkCharges = false`.

### Пример мульти-варианта

Неделя 7 дней, рабочих дней 5. Вариант A: 2 рабочих дня, аренда 1400/нед, 10%, партнёрские `true`, брутто `false`, пробег `true`. Вариант B: 3 рабочих дня, аренда 2100/нед, 15%, партнёрские `false`, брутто `true`, пробег `false`. Остальные входные данные как в примере выше: `salaryGross = 2000`, `uberGross = 1200`, `freenowGross = 500`, `boltGross = 300`, `cash = 350`, `grossEarningTotal = 2200`, `mileageKm = 2800`, `fuel = 400`, `tripsTotal > 0`, город Лодзь.

```text
rentalRaw          = 2 * 1400 / 7 + 3 * 2100 / 7
                   = 400 + 900 = 1300
rental_for_period  = 1300
rental_weekly      = (2*1400 + 3*2100) / 5 = 9100 / 5 = 1820
commission_percent = (2*10 + 3*15) / 5 = 65 / 5 = 13

vat_uber     = 1200*0.4*0.10 + 1200*0.6*0.15 = 48 + 108 = 156
vat_freenow  = 500*0.4*0.10  + 500*0.6*0.15  = 20 + 45  = 65
vat_bolt     = 300*0.4*0.10  + 300*0.6*0.15  = 12 + 27  = 39
vat          = 2000*0.4*0.10 + 2000*0.6*0.15 = 80 + 180 = 260

partner_days = 2 -> partnerFee = round(45 * 2 / 5, 2) = 18.00
brutto_days  = 3 -> bruttoCommission = round(2200 * 0.01 * 3 / 5, 2) = 13.20
mileage_days = 2 -> mileageFee = round(100 * 2 / 5, 2) = 40.00

salary = round(2000 - 1300 - 18 - 260, 2) = 422
total  = round(2000 - 350 - 260 - 13.20 - 1300 - 400 - 40 - 18, 2) = -381.20
```

Проверка: `422 - (-381.20) = 803.20`; `Cash + Brutto + Fuel + Mileage = 350 + 13.20 + 400 + 40 = 803.20`.

### SQL: какие варианты пересекают неделю и сколько дней

```sql
SELECT
    p.id AS period_id,
    wv.variant_number,
    GREATEST(p.start_date, @start) AS slice_from,
    LEAST(COALESCE(p.end_date, @end), @end) AS slice_to,
    DATEDIFF(LEAST(COALESCE(p.end_date, @end), @end),
             GREATEST(p.start_date, @start)) + 1 AS overlap_days
FROM driver_work_variant_periods p
JOIN work_variants wv ON wv.id = p.work_variant_id
WHERE p.driver_id = @driver_id
  AND p.start_date <= @end
  AND (p.end_date IS NULL OR p.end_date >= @start)
ORDER BY slice_from, slice_to;
```

Если строк >= 2 — в ведомости будет `Multiple_Commission = 1`. Для распределения рабочих дней по кускам удобно соединить список рабочих дат с кусками:

```sql
WITH RECURSIVE dates AS (
    SELECT @start AS d
    UNION ALL
    SELECT DATE_ADD(d, INTERVAL 1 DAY) FROM dates WHERE d < @end
),
worked AS (
    SELECT DISTINCT dates.d
    FROM dates
    JOIN cell_statuses cs
      ON cs.client_id = @driver_id AND cs.category = 'drivers'
     AND cs.start_date <= dates.d AND cs.end_date >= dates.d
    JOIN statuses s ON s.id = cs.status_id AND s.category = 'drivers'
    WHERE COALESCE(s.is_transition, 0) <> 1
      AND LOWER(TRIM(s.name)) IN
          ('о','o','0','работает','робота','працює','працюе','work','working')
),
slices AS (
    SELECT p.id AS period_id, p.work_variant_id, wv.variant_number,
           GREATEST(p.start_date, @start) AS slice_from,
           LEAST(COALESCE(p.end_date, @end), @end) AS slice_to
    FROM driver_work_variant_periods p
    JOIN work_variants wv ON wv.id = p.work_variant_id
    WHERE p.driver_id = @driver_id
      AND p.start_date <= @end
      AND (p.end_date IS NULL OR p.end_date >= @start)
)
SELECT s.period_id, s.variant_number, s.slice_from, s.slice_to,
       COUNT(w.d) AS worked_days
FROM slices s
LEFT JOIN worked w
  ON w.d BETWEEN s.slice_from AND s.slice_to
GROUP BY s.period_id, s.variant_number, s.slice_from, s.slice_to
ORDER BY s.slice_from;
```

## Топливо (Orlen + UTA) и делитель

### Источник строк

`FuelConsumptionReader::between($startDate, $endDate, $vehicleIds, $regNumbers)` объединяет **две таблицы**:

| Таблица | `fuel_source` | Важные поля |
|---|---|---|
| `orlen_fuel_card_consumptions` | `orlen` | `vehicle_id`, `car_number`, `transaction_date`, `transaction_at`, `total`, `payload` |
| `uta_fuel_card_consumptions` | `uta` | `vehicle_id`, `car_number`, `transaction_date`, `transaction_at`, `total`, `payload` |

Фильтры чтения:
- `transaction_date BETWEEN startDate AND endDate` (включительно);
- если `vehicleIds` не пуст — `vehicle_id IN (vehicleIds)` (для обоих источников);
- если `vehicleIds` пуст — `car_number IN (regNumbers)` (только этот фолбэк; используется, когда у водителя нет машин по usage/календарю/назначениям, но есть машины с госномерами из `vehicles`).

```sql
-- Все строки топлива для списка машин за период
SELECT 'orlen' AS fuel_source, vehicle_id, car_number, transaction_date, transaction_at, total, payload
FROM orlen_fuel_card_consumptions
WHERE transaction_date BETWEEN @start AND @end
  AND vehicle_id IN (101, 102, 103)
UNION ALL
SELECT 'uta' AS fuel_source, vehicle_id, car_number, transaction_date, transaction_at, total, payload
FROM uta_fuel_card_consumptions
WHERE transaction_date BETWEEN @start AND @end
  AND vehicle_id IN (101, 102, 103);

-- Итог по источникам без деления (верхняя оценка, см. деление ниже)
SELECT fuel_source, COUNT(*) AS ops, ROUND(SUM(total), 2) AS amount
FROM (
    SELECT 'orlen' AS fuel_source, total
    FROM orlen_fuel_card_consumptions
    WHERE transaction_date BETWEEN @start AND @end
      AND vehicle_id IN (101, 102, 103)
    UNION ALL
    SELECT 'uta' AS fuel_source, total
    FROM uta_fuel_card_consumptions
    WHERE transaction_date BETWEEN @start AND @end
      AND vehicle_id IN (101, 102, 103)
) t
GROUP BY fuel_source;
```

`vehicleIds`/`regNumbers` берутся из списка машин периода (раздел 5). Если машин нет совсем — топливо не читается (`collect()`), `Fuel = 0`.

### Момент транзакции

Для каждой строки определяется `txMoment` (используется для проверки владения машиной и деления):

1. Для Orlen — попытка восстановить время из JSON `payload`:
   - `dateOfTransaction` — число (Excel serial): если есть дробная часть, это дата+время в таймзоне `Europe/Warsaw`, пересчёт от 1899-12-30; целое число без времени пропускается (идём дальше);
   - `dateOfTransaction` — строка: парсится в `Europe/Warsaw`; если время не `00:00:00` или в строке явно есть `HH:MM`, берётся оно;
   - иначе ключи `timeOfTransaction`, `time_of_transaction`, `transactionTime`: число `0 < t < 1` трактуется как доля суток от даты `dateOfTransaction`, строка `HH:MM[:SS]` — как время от даты `dateOfTransaction`.
2. Если из payload время не получено — `transaction_at` (как есть, формат `Y-m-d H:i:s`).
3. Если нет и `transaction_at` — `transaction_date 00:00:00`.

Для UTA `payload` обычно не содержит Orlen-полей, поэтому используется `transaction_at`, иначе полночь `transaction_date`.

### Начисление суммы на водителя

Для каждой строки топлива:

```text
vid = строка.vehicle_id (если не пусто/не 0),
      иначе поиск машины по car_number среди машин периода (vehicleByReg)

totalVal = parseMoney(строка.total)

если vid IS NULL или totalVal <= 0:
    assigned = totalVal
иначе:
    divisor = fuelDivisorForDriverAtMoment(driverId, vid, txMoment)
    если divisor IS NULL:
        строка пропускается (этому водителю не начисляется)
    иначе:
        assigned = round(totalVal / divisor, 2)

fuel += assigned
если fuel_source = 'uta':  fuelUta  += assigned
если fuel_source = 'orlen': fuelOrlen += assigned
```

Особенности:
- Если `total <= 0`, сумма не делится и прибавляется как есть (`assigned = total`). Нулевые строки вклада не дают; отрицательные (сторно/возврат) уменьшат `Fuel`.
- `fuelDivisor = NULL` означает «водитель в этот момент не владел машиной по правилам расчёта» — строка полностью игнорируется для него.
- Деление выполняется **по каждой строке отдельно** и округляется до 2 знаков до суммирования. Поэтому сумма долей нескольких водителей может отличаться от исходного `total` на копейки.
- Итог: `Fuel = round(fuel, 2)`, `Orlen = round(fuelOrlen, 2)`, `UTA = round(fuelUta, 2)`.
- В `payload` ключи `Orlen` и `UTA` добавляются **только если значение != 0**. В `components` всегда есть `fuel`, `fuel_orlen`, `fuel_uta`.
- В БД `payload` хранит `Fuel`/`Orlen`/`UTA` положительными; при отправке в Zoho положительные значения превращаются в отрицательные (`negatePositiveCurrency`).

### Кто «владеет» машиной в момент заправки (`fuelDivisorForDriverAtMoment`)

Задача делителя: если на машине в момент заправки «числятся» несколько водителей, сумма делится между ними поровну. Правила различают **старые ячейки без времени** и **ячейки/переходы с точным временем**.

#### Статусы, которые учитываются для топлива

Для топлива подходит более широкий набор статусов, чем «рабочий» для `worked_days`:

- `statuses.is_transition` не равен 1;
- имя статуса (lower, trim, пробелы удалены) не пустое;
- имя не маркер перехода: не `перех`, `переход`, `перехід`;
- имя не маркер увольнения. Маркеры увольнения (поиск подстроки в нормализованном имени): `звіл`, `звiл`, `звіль`, `звиль`, `увол`, `уволь`, `увіль`, `увиль`, `dismiss`, `fired`, `terminat`.

То есть выходной/off-статус тоже даёт «владение» машиной, если это не переход и не увольнение.

Дополнительно:
- **OTP-статус** — имя (lower, пробелы удалены) содержит `отп`, `отпуск` или `відпуст`. Если среди владельцев есть и OTP-only, и обычные водители, OTP-доли отбрасываются (`dropOtpSharesWhenOthersWork`).
- **Увольнение** на машине в дату (`driverHasDismissedStatusOnVehicleOnDate`) исключает водителя из списка владельцев (но в explicit-режиме уволенный с `fuel_boundary_at` может владеть до границы, см. ниже).

#### Владение по календарю на момент

`driverHasWorkedCalendarOwnershipAtMoment(driverId, vehicleId, moment)`:
1. Берутся `cell_statuses` водителя на машине за дату момента (`start_date <= date <= end_date`), статус — fuel-ownership (см. выше).
2. Если в дату есть `driver_transitions` с `effective_at` для этой машины (`from_car_id`/`to_car_id`), машина уточняется:
   - если `moment < effective_at` — водитель числится на `from_car_id` (и не на `to_car_id`);
   - если `moment >= effective_at` — на `to_car_id` (и не на `from_car_id`).
3. Возвращает `true`, если итоговая машина совпадает с `vehicleId`.

#### Общий фолбэк владения `driverHasFuelOwnershipAtMoment`

1. Если календарное владение на момент = `true` → `true`.
2. Если на машине в этот момент есть **хотя бы один** календарный владелец (`countDriversWithCalendarFuelOwnershipAtMoment > 0`) → `false` для всех, кого нет в календаре (календарь главнее usage-периодов).
3. Если календарных владельцев нет, но есть `driver_vehicle_usage_periods`, покрывающий момент (`started_at <= moment` И (`ended_at IS NULL` OR `ended_at > moment`)) → `true`.
4. Иначе — `true`, если у водителя есть рабочий статус в `cell_statuses` на этой машине в дату (узкий список рабочих статусов из `worked_days`).

#### Два режима делителя

**A. На дату/машину есть точное время** (`vehicleMomentHasExplicitFuelTime = true`), если:
- есть ячейка `cell_statuses` этой машины на дату с непустым `fuel_boundary_at` и `start_date` ячейки совпадает с датой; или
- есть `driver_transitions`, касающийся машины, с `departed_at < effective_at` (разрыв владения), и этот разрыв пересекает дату (`departed_at <= конец дня` И `effective_at > начало дня`).

Тогда:
1. `baseOwners` = `legacyListedFuelOwners(vehicle, moment)`; если он вернул `null` — `driversPassingLegacyFuelOwnership` (объединение водителей из ячеек машины на дату, usage-владельцев на момент и `driver_id` переходов, касающихся машины/даты; фильтр: владение на момент и не уволен на дату).
2. `applyExplicitFuelTimes(baseOwners, vehicle, moment)`:
   - для каждой ячейки машины на дату с непустым `fuel_boundary_at`:
     - если статус увольнения и `moment < fuel_boundary_at` и `start_date` ячейки = дата → добавить водителя (уволенный владеет до границы); иначе для уволенного ничего не делать;
     - если статус не увольнения и `moment < fuel_boundary_at` и `start_date` ячейки = дата → **удалить** водителя из владельцев (работа начинается после момента);
   - для каждого перехода с разрывом (`departed_at < effective_at`), касающегося машины на дату: если `departed_at <= moment < effective_at` → удалить `transition.driver_id` из владельцев.
3. `dropOtpSharesWhenOthersWork(owners, vehicle, date)` — если есть и OTP-only, и другие, OTP-only убрать.
4. Если `driverId` не входит в итоговый список → `fuelDivisor = null` (строка пропускается). Иначе делитель = `count(owners)` (минимум 1).

**B. Точного времени нет** → `legacyFuelDivisor`:
1. Если `driverHasFuelOwnershipAtMoment(driverId, vehicle, moment)` = `false` → `null`.
2. Если у водителя есть статус увольнения на этой машине в дату → `null`.
3. `owners = legacyListedFuelOwners(vehicle, moment)`:
   - календарные владельцы машины на дату (fuel-ownership статусы, кроме уволенных), отфильтрованные по `driverHasWorkedCalendarOwnershipAtMoment` на момент; если непусто — вернуть их;
   - иначе, если нет таблицы `driver_vehicle_usage_periods` → `null`;
   - иначе usage-водители на момент (`started_at <= moment`, `ended_at IS NULL OR ended_at > moment`); если таблица `cell_statuses/statuses` есть — исключить уволенных на дату; если после фильтра пусто — вернуть пустой список (это значит «водителей нет»), иначе список.
4. Если `owners === null` → делитель = `countDriversSharingFuelAtMoment(vehicle, moment)` (если > 0, иначе `null`):
   - если есть календарные владельцы на момент (кроме уволенных) → их количество;
   - иначе usage-водители на момент; если таблица календаря есть — считать только не уволенных на дату; если все уволены → `0`; если таблица календаря недоступна → количество usage;
   - если usage-водителей нет/таблицы нет → `1`.
5. Иначе `owners = dropOtpSharesWhenOthersWork(owners, vehicle, date)`; если `driverId` не в списке → `null`; иначе `count(owners)`.

Краткая логика: **календарь + переходы + точные времена границ главнее usage-периодов**; при отсутствии календарных владельцев используется usage; в самом старом фолбэке делитель = 1 (не делим, чтобы не потерять топливо).

### SQL для проверки владельцев на дату (упрощённо)

Точные правила с временами реализованы в PHP; для аналитической проверки кандидатов на дату удобно использовать такой запрос (без разрывов переходов):

```sql
-- Кандидаты-владельцы машины на дату (без точного времени переходов)
SELECT DISTINCT cs.client_id AS driver_id, s.name AS status_name
FROM cell_statuses cs
JOIN statuses s ON s.id = cs.status_id AND s.category = 'drivers'
WHERE cs.car_id = @vehicle_id
  AND cs.category = 'drivers'
  AND cs.start_date <= @date
  AND cs.end_date >= @date
  AND COALESCE(s.is_transition, 0) <> 1
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT IN ('перех', 'переход', 'перехід')
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%звіл%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%звiл%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%звіль%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%звиль%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%увол%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%уволь%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%увіль%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%увиль%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%dismiss%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%fired%'
  AND REPLACE(LOWER(TRIM(s.name)), ' ', '') NOT LIKE '%terminat%';
```

И для сверки «сколько раз водитель получил топливо» можно сравнить `payload.Fuel` с суммой распределённых строк — но распределение зависит от моментов и статусов, поэтому точное воспроизведение в SQL требует повторить переходы и `fuel_boundary_at`.

## Финансовые проводки, Cash_Flow, «Ведомость» и страховой фонд

### Проводки и знак суммы

Источник — `driver_financial_items` + `driver_financial_item_categories`. Период определяется по `accrual_date BETWEEN startDate AND endDate` (включительно).

Для всех сумм ведомости используется одна функция знака `resolveCashFlowSignedAmount(type, amount)`:

```text
если amount < 0:  вернуть amount как есть (уже со знаком)
если type = 'fine' и amount > 0:  вернуть -amount (расход)
иначе:  вернуть amount
```

То есть штраф может быть сохранён как положительным, так и отрицательным; в ведомости он всё равно уменьшит сумму. Бонус/премия с положительной суммой увеличивает, с отрицательной — уменьшает.

### Именованные статьи (`Traffic_Accident`, `Franchise_Expansion`, `Award`, `Fines`, `Cash_Deposit`)

`cashArticleTotalsForPeriod` берёт **только активные категории** (`is_active = 1`) и сравнивает имя категории без учёта регистра после `trim`:

| Поле `payload` | Категория в БД (сравнение `LOWER(TRIM(name))`) |
|---|---|
| `Traffic_Accident` | `дтп` |
| `Franchise_Expansion` | `пополнение франшизы` |
| `Award` | `премия` |
| `Fines` | `штраф` |
| `Cash_Deposit` | `внесение наличных` |

Каждая сумма = сумма `resolveCashFlowSignedAmount(type, amount)` по всем проводкам водителя за период с подходящей активной категорией. Если категория неактивна (`is_active = 0`) или её нет — сумма `0`.

```sql
-- Именованные статьи за период
SELECT
    LOWER(TRIM(c.name)) AS category_key,
    ROUND(SUM(
        CASE
            WHEN i.amount < 0 THEN i.amount
            WHEN i.type = 'fine' AND i.amount > 0 THEN -i.amount
            ELSE i.amount
        END
    ), 2) AS signed_total
FROM driver_financial_items i
JOIN driver_financial_item_categories c ON c.id = i.category_id
WHERE i.driver_id = @driver_id
  AND i.accrual_date BETWEEN @start AND @end
  AND c.is_active = 1
  AND LOWER(TRIM(c.name)) IN (
      'дтп', 'пополнение франшизы', 'премия', 'штраф', 'внесение наличных'
  )
GROUP BY LOWER(TRIM(c.name));
```

### `Cash_Flow`

`Cash_Flow` за период = сумма всех проводок периода, **кроме** категорий с именем (lower, trim) `дтп` и `ведомость`, по тем же правилам знака, **плюс** сумма статьи «Ведомость» за период **предыдущей ведомости** водителя.

Особенности:
- фильтр по активности категории в `Cash_Flow` **не применяется**: если проводка есть и её категория не называется `дтп`/`ведомость` (или категория вообще отсутствует/`NULL`), она войдёт в `Cash_Flow`;
- «ДТП» не входит в `Cash_Flow` никогда (оно меняет страховой фонд, а не рух коштів);
- «Ведомость» **своей** недели в `Cash_Flow` не входит: она попадёт в `Cash_Flow` **следующей** ведомости;
- предыдущая ведомость ищется как `zoho_driver_profit_reports`, где `driver_id = X` и `period_end_date < startDate`, сортировка `period_end_date DESC, id DESC`, первая строка. Если её нет — добавка 0.
- если у предыдущей ведомости есть проводки «Ведомость» (активная категория) в её собственном периоде, их подписанная сумма прибавляется к `Cash_Flow` текущей.

```sql
-- Cash_Flow за период: проводки периода (без ДТП и Ведомости) + Ведомость прошлой ведомости
WITH prev AS (
    SELECT period_start_date, period_end_date
    FROM zoho_driver_profit_reports
    WHERE driver_id = @driver_id
      AND period_end_date < @start
    ORDER BY period_end_date DESC, id DESC
    LIMIT 1
)
SELECT ROUND(
    (SELECT COALESCE(SUM(
                CASE
                    WHEN i.amount < 0 THEN i.amount
                    WHEN i.type = 'fine' AND i.amount > 0 THEN -i.amount
                    ELSE i.amount
                END
            ), 0)
     FROM driver_financial_items i
     LEFT JOIN driver_financial_item_categories c ON c.id = i.category_id
     WHERE i.driver_id = @driver_id
       AND i.accrual_date BETWEEN @start AND @end
       AND LOWER(TRIM(COALESCE(c.name, ''))) NOT IN ('дтп', 'ведомость'))
    +
    (SELECT COALESCE(SUM(
                CASE
                    WHEN i.amount < 0 THEN i.amount
                    WHEN i.type = 'fine' AND i.amount > 0 THEN -i.amount
                    ELSE i.amount
                END
            ), 0)
     FROM prev p
     JOIN driver_financial_items i
       ON i.driver_id = @driver_id
      AND i.accrual_date BETWEEN p.period_start_date AND p.period_end_date
     JOIN driver_financial_item_categories c ON c.id = i.category_id
     WHERE c.is_active = 1
       AND LOWER(TRIM(c.name)) = 'ведомость')
, 2) AS cash_flow;
```

### «Ведомость» (`Actually_issued` / `statement`)

Сумма статьи «Ведомость» за период `[startDate, endDate]` (только активные категории, знак по общему правилу) — это `statementIssuedForPeriod()`:

```text
Actually_issued = round(SUM(подписанных сумм активной категории 'ведомость'
                           за accrual_date в [startDate, endDate]), 2)
```

Эта сумма:
- пишется в колонку `zoho_driver_profit_reports.actually_issued`;
- дублируется в `payload.Actually_issued` и `payload.Actually_Issued` (второе — для старых чтений);
- в Zoho payload поле `Actually_Issued` удаляется (`unset`), остаётся `Actually_issued`.

`statement` в `payload` текущей ведомости — это **сумма «Ведомости» прошлой ведомости со знаком минус**:

```text
если есть prev:
    statement = -ABS(Actually_issued(prev.period_start_date, prev.period_end_date))
иначе:
    statement = null
```

`statement` в БД и в Zoho всегда неположительный (`-ABS(...)`); в коде это `statementForZoho()`.

```sql
-- Текущая Ведомость (Actually_issued) и statement по прошлой ведомости
WITH prev AS (
    SELECT period_start_date, period_end_date
    FROM zoho_driver_profit_reports
    WHERE driver_id = @driver_id
      AND period_end_date < @start
    ORDER BY period_end_date DESC, id DESC
    LIMIT 1
),
issued AS (
    SELECT
        COALESCE(SUM(
            CASE
                WHEN i.amount < 0 THEN i.amount
                WHEN i.type = 'fine' AND i.amount > 0 THEN -i.amount
                ELSE i.amount
            END
        ), 0) AS current_issued
    FROM driver_financial_items i
    JOIN driver_financial_item_categories c ON c.id = i.category_id
    WHERE i.driver_id = @driver_id
      AND i.accrual_date BETWEEN @start AND @end
      AND c.is_active = 1
      AND LOWER(TRIM(c.name)) = 'ведомость'
)
SELECT
    ROUND(issued.current_issued, 2) AS actually_issued,
    CASE
        WHEN EXISTS (SELECT 1 FROM prev) THEN -ABS(ROUND((
            SELECT COALESCE(SUM(
                CASE
                    WHEN i.amount < 0 THEN i.amount
                    WHEN i.type = 'fine' AND i.amount > 0 THEN -i.amount
                    ELSE i.amount
                END
            ), 0)
            FROM prev p
            JOIN driver_financial_items i
              ON i.driver_id = @driver_id
             AND i.accrual_date BETWEEN p.period_start_date AND p.period_end_date
            JOIN driver_financial_item_categories c ON c.id = i.category_id
            WHERE c.is_active = 1
              AND LOWER(TRIM(c.name)) = 'ведомость'
        ), 2))
        ELSE NULL
    END AS statement
FROM issued;
```

#### Перенос «Ведомости» на следующую ведомость

При сохранении текущей ведомости `carryStatementToNextReport($report, $issued, $pushZoho)`:
1. Находит **следующую** ведомость: `driver_id = report.driver_id` и `period_start_date > report.period_end_date`, сортировка `period_start_date ASC, id ASC`, первая.
2. Если следующей нет — ничего не делает.
3. Записывает следующей ведомости:
   - `payload.statement = -ABS($issued)`;
   - `payload.Cash_Flow = calculateCashFlowForDriverPeriod(next.driver_id, next.start, next.end)` — пересчёт с учётом «Ведомости» текущей (она становится «прошлой» для следующей);
   - `components.cash_flow` = этот `Cash_Flow`;
   - сохраняет строку.
4. Если `pushZoho` и есть `zoho_record_id` следующей — отправляет в Zoho `statement` и `Cash_Flow` с `trigger: workflow` (чтобы workflow пересчитал `balance` по формуле Zoho).
5. `actually_issued` следующей ведомости **не трогается**: это её собственная выдача.

При массовом пересчёте с отложенной записью (`deferReportWrites`) перенос выполняется после записи пачки: `carryDeferredStatementsToNextWeek()` проходит по `pendingReportWrites`, берёт `actually_issued` (или пересчитывает сумму) и вызывает перенос.

### `previous_balance` и `balance`

- `previous_balance` в `payload` = `prev.balance ?? prev.salary`, где `prev` — предыдущая ведомость (`period_end_date < startDate`, `ORDER BY period_end_date DESC, id DESC`). Если предыдущей нет — поле не добавляется.
- Колонка `balance`:
  - если в существующей строке `balance` уже не NULL — **сохраняется как есть** (ручное/историческое значение не перетирается);
  - если строка новая или `balance` был NULL — записывается `Salary`.
- В Zoho `balance` обновляется workflow по `statement`; локальная колонка `balance` нужна для `previous_balance` и отчётности.

```sql
-- Предыдущая ведомость и previous_balance
SELECT id, period_start_date, period_end_date, salary, balance,
       COALESCE(balance, salary) AS previous_balance
FROM zoho_driver_profit_reports
WHERE driver_id = @driver_id
  AND period_end_date < @start
ORDER BY period_end_date DESC, id DESC
LIMIT 1;
```

### Страховой фонд (`Insurance_Fund`)

Страховой фонд — это **живое поле Zoho CRM `Contacts.Insurance_Fund`** (в MySQL отдельной таблицы/колонки нет; в ведомости лежит только снимок в JSON).

Факторы, меняющие фонд при изменении проводок (`DriverInsuranceFundService`):
- категория (lower, trim) `дтп` → `fundEffect = -ABS(amount)` (списывает фонд);
- категория `пополнение франшизы` → `fundEffect = +ABS(amount)` (пополняет фонд);
- остальные категории (включая `внесение наличных`) → `0` (только `categoryKind` распознаёт `внесение наличных` как `cash_in`, но в `fundEffect` оно возвращает 0).

`applyItemChange($before, $after)`:

```text
delta = fundEffect(after) - fundEffect(before)
если ABS(delta) >= 0.005:
    fund = readFund(Contacts.Insurance_Fund)
    writeFund(fund + delta)        // округление до 2, не ниже 0
```

При сохранении проводки через одиночный контроллер дополнительно вызывается `reconcileRestorePair($before, $after)`:
- если после изменения это «ДТП» (создано/изменено), создаётся или обновляется парная проводка в активной категории «Пополнение франшизы» с той же суммой `ABS(amount)`, тем же `driver_id`/`датой`/`accrual_date` и комментарием `'Авто: ДТП → фонд'`, `type = 'fine'`;
- парная проводка проходит через `applyItemChange`, то есть её эффект `+amount` компенсирует эффект `-amount` от ДТП;
- если проводка перестала быть «ДТП» или удалена — парная удаляется с обратным `applyItemChange`.
- При массовых операциях (`flushInsuranceFundChanges`) вызывается только `applyItemChange` без создания пары. Поэтому при сверке фонда всегда проверяйте наличие/удаление парной проводки «Пополнение франшизы» с комментарием `'Авто: ДТП → фонд'`.

#### Снимок фонда при расчёте (`snapshot`)

При расчёте ведомости берётся `insurance_fund_target` итогового варианта (в мульти-варианте — средневзвешенный по рабочим дням, см. раздел 7), округляется до 2 знаков:

```text
fact  = readFund(Contacts.Insurance_Fund)   // 0, если не удалось прочитать
target = round(insurance_fund_target, 2)
delta = round(target - fact, 2)

action = delta > 0.005  ? 'charge'
       : delta < -0.005 ? 'refund'
       : 'ok'

hint = delta > 0.005  ? "Доначислить с водителя <delta> zł"
     : delta < -0.005 ? "Вернуть водителю <abs(delta)> zł"
     : "Фонд совпадает с нормой варианта"
```

Это значения в `components.insurance_fund_target/fact/delta/action/hint` (и `payload` не меняют `Salary`/`Total`: фонд **не добирается из Salary**).

#### Сохранение фонда при записи ведомости (`applyInsuranceFundWeeklyTopup`)

Перед записью строки ведомости `balanceForStatement()`:

1. Читает текущий `Contacts.Insurance_Fund` (`current`).
2. Берёт `previousTopup` из `existing.components.insurance_auto_topup` (старый механизм автодобора; у новых ведомостей 0).
3. Считает `after = round(current - previousTopup, 2)`; если `after < 0`, то `after = 0`.
4. `auto_topup = 0.0` (новый автодобор из Salary не делается).
5. Пишет в Zoho `Contacts`:
   - `Insurance_Fund = after` (округление до 2, не ниже 0);
   - `Insurance_Fund_Delta = target - after` (если `writeFund` получил target);
   - запись не уходит, если оба значения уже совпадают в пределах 0.005.
6. Возвращает `before = after`, `after`, `target`, `delta = target - after`, `auto_topup = 0`, `pushed`.

В `payload` и `components`:
- `payload.insurance_fund = after`;
- `components.insurance_fund_before = after`, `insurance_fund = after`, `insurance_fund_fact = after`, `insurance_fund_target = target`, `insurance_fund_delta = target - after`, `insurance_fund_action = charge/refund/ok` (порог 0.005), `insurance_fund_hint`, `insurance_auto_topup = 0`, `insurance_fund_pushed = pushed`;
- `components.salary` и `components.total`.

Смысл: ведомость **копирует остаток фонда** в `Client_Reports.insurance_fund`, снимает ранее записанный автодобор (если он был), но **не меняет Salary/Total** и не начисляет новый автодобор. `Contacts.Insurance_Fund` меняют только проводки «ДТП»/«Пополнение франшизы».

### Пересчёт `Cash_Flow` и статей без полного пересчёта ведомости

- `syncCashFlowForAccrualDate(driverId, accrualDate, pushZoho=true)` — находит все ведомости, в чей период `period_start_date <= accrualDate <= period_end_date` попадает дата, и для каждой:
  - пересчитывает `Cash_Flow`, статьи (`Traffic_Accident`, `Franchise_Expansion`, `Award`, `Fines`, `Cash_Deposit`), `Actually_issued`;
  - обновляет `payload`, `components`, `actually_issued` в БД;
  - отправляет в Zoho `Cash_Flow`, статьи и `Actually_issued` с workflow;
  - вызывает `carryStatementToNextReport($report, $issued, $pushZoho)`.
- `syncCashFlowForExactPeriod(startDate, endDate, dbOnly=false, resetLegacyFields=false)` — то же для всех ведомостей точного периода; при `dbOnly=true` не пушит в Zoho; при `resetLegacyFields=true` дополнительно шлёт `field1 = 0`; массово отправляет обновления в Zoho пачками с workflow.
- Эти методы не пересчитывают `Salary`, `Total`, пробег, топливо и `worked_days` — только финансовые статьи и `Cash_Flow`.

```sql
-- Проверка: какие ведомости затронет проводка с accrual_date = @date
SELECT id, driver_id, period_start_date, period_end_date, actually_issued
FROM zoho_driver_profit_reports
WHERE @date BETWEEN period_start_date AND period_end_date;
```

## Сохранение, payload, знаки и Zoho

### Как сохраняется ведомость

`upsertReportForDriver($driverZohoId, $startDate, $endDate, ...)`:

1. Проверяет `drivers.enable_reports`; при `false` — `skipped`.
2. Считает `calculateForDriver()` (разделы 4–9).
3. Ищет **предыдущую** ведомость: `driver_id = X`, `period_end_date < startDate`, сортировка `period_end_date DESC, id DESC`, первая.
4. `previous_balance = prev.balance ?? prev.salary ?? null`; если не null — в `payload.previous_balance`.
5. Считает `Actually_issued = statementIssuedForPeriod(driver_id, startDate, endDate)` — подписанная сумма активной статьи «Ведомость» за текущий период.
6. `statement`:
   - если `prev` есть: `-ABS(Actually_issued(prev.period_start_date, prev.period_end_date))`;
   - если `prev` нет: `null`.
   Поле всегда пишется в `payload` (может быть `null`).
7. Делает снимок страхового фонда (`insurance_fund`) и заполняет `payload.insurance_fund`, см. раздел 9.
8. `work_days` = `components.worked_days`, если ключ есть и не null.
9. `balance`:
   - существующая строка и `balance IS NOT NULL` → сохраняется старое значение (ручное/историческое не перетирается);
   - иначе → `Salary`.
10. `updateOrCreate` по ключу `driver_id + period_start_date + period_end_date`.
11. `actually_issued = $issued` (подписанная сумма, не `ABS`).
12. Если не отложенная запись — переносит `statement` на следующую ведомость (`carryStatementToNextReport`, раздел 9).
13. Отправляет в Zoho `Client_Reports` (если `pushToZoho` и есть/создан `zoho_record_id`), `trigger: ['workflow']` на создании и на обновлении (если `useWorkflowTriggerOnUpdate`).

При массовом расчёте (`deferReportWrites`) строки копятся в `pendingReportWrites`, а переносы `statement` на следующую неделю выполняются после записи пачки (`carryDeferredStatementsToNextWeek`).

### Что лежит в JSON-колонках

| Колонка | Содержимое |
|---|---|
| `payload` | плоские поля для Zoho (`Driver`, `Name`, `City`, `Period`, `Salary`, `Total`, `Gross_Profit*`, `Cash*`, `VAT_8*`, `Rental_Price`, `Partner_Services`, `Mileage`, `Mileage_Penalty`, `Commission_Brutto`, `Fuel`, `Orlen`/`UTA` при != 0, статьи, `gross_earning*`, `Trips_*`, `Variant`, `Multiple_Commission`, `Option_Details`) + служебные `previous_balance`, `Actually_issued`, `Actually_Issued`, `statement`, `work_days`, `insurance_fund` |
| `components` | промежуточные значения: `net_profit_base`, `uber` (`net/gross/cash/cashless/gross_from_table/has_gross_field`), `freenow`, `bolt`, `cash_total`, `cashless_total`, `cash_flow`, `accident_amount`, `franchise_replenishment`, `award`, `fines`, `cash_deposit`, `trips_*`, `weekly_earnings`, `gross_earning*`, `fuel*`, `mileage_*`, `partner_*`, `apply_*`, `is_lodz`, `brutto_commission*`, `insurance_fund_*`, `multiple_commission`, `option_details`, `variant_slices`, `commission_percent`, `vat_amount`, `rental_*`, `worked_days`, `salary`, `total` |
| `sources` | счётчики строк сводок: `uber_rows`, `freenow_rows`, `bolt_secret_rows` |
| `vehicles` | машины, использованные в расчёте (id/номер/марка и т.п. из `getDriverVehiclesForPeriod`) |

`payload` и `components` — основной источник для проверки истории: если плоская колонка отсутствует (например, `Commission_Brutto`, `Cash_Flow`, статьи), значение ищите в JSON.

### Преобразования знаков при записи и отправке в Zoho

| Поле | В БД (`zoho_driver_profit_reports`) | В Zoho `Client_Reports` |
|---|---|---|
| `Fuel`, `Orlen`, `UTA` | положительные (или 0/отсутствует `Orlen`/`UTA` в payload) | если > 0 — отправляется отрицательным (`negatePositiveCurrency`) |
| `Mileage_Penalty` | положительная сумма штрафа | если > 0 — отправляется отрицательной (`-abs`) |
| `Salary`, `Total`, `Gross_Profit*`, `Cash*`, `VAT_8*`, `Rental_Price`, `Partner_Services`, `Commission_Brutto` | как в формулах (знак сохраняется) | как есть |
| `statement` | всегда `-ABS(...)` или `null` | всегда `-ABS(...)` или `null` (`applyStatementToZohoPayload`) |
| `Actually_issued` | подписанная сумма активной статьи «Ведомость» за период | отправляется поле `Actually_issued` |
| `Actually_Issued` | дубль в локальном `payload` для старых чтений | **удаляется** (`unset`) перед отправкой; в API поле `Actually_Issued` не уходит |
| `previous_balance` | есть в payload, если была предыдущая ведомость | уходит как есть |
| `insurance_fund` | остаток из Zoho CRM после `applyInsuranceFundWeeklyTopup` | уходит как есть |
| `Traffic_Accident`, `Franchise_Expansion`, `Award`, `Fines`, `Cash_Deposit` | подписанные суммы по статьям | как есть |
| `Cash_Flow` | подписанная сумма | как есть (при изменении проводок обновляется отдельно) |

После отправки/создания в Zoho возвращается `zoho_record_id`, он сохраняется в строке. При обновлении существующей записи локальная строка обновляется до/после push; при `pushToZoho=false` возвращается `deferred` с `zoho_payload` без отправки.

### Что именно уходит в Zoho при пересчёте проводок

- `syncCashFlowForAccrualDate`/`syncCashFlowForExactPeriod` обновляют в записи `Client_Reports`: `Cash_Flow`, `Traffic_Accident`, `Franchise_Expansion`, `Award`, `Fines`, `Cash_Deposit`, `Actually_issued` (и при `resetLegacyFields` — `field1 = 0`), с `trigger: ['workflow']`.
- `carryStatementToNextReport` обновляет следующую запись: `statement` и `Cash_Flow`, `trigger: ['workflow']`. Workflow Zoho (`<SJ Update Client Balance>`) пересчитывает `balance` по `statement`/`Actually_issued`.
- Полный пересчёт ведомости (`upsertReportForDriver`) отправляет весь `zohoPayload`, но только если строка не была отфильтрована по `enable_reports`.

### Мини-таблица диагностики расхождений

| Симптом | Вероятная причина | Где проверить |
|---|---|---|
| `Salary = 0`, хотя сводки есть | нет рабочих статусов в `cell_statuses` за период → `worked_days = 0`, `applyWorkCharges = false` | `worked_days`, `components.work_charges_applied` |
| `Rental_Price = 0` при работе | у варианта `rental_price = 0` и у основной машины нет `rental_price` | `components.rental_source`, `components.rental_weekly` |
| `Partner_Services = 0` | один из флагов: `no_worked_days`, `flag_off`, `no_earnings`, `no_trips`; либо город не Лодзь и `165` тоже возможен | `components.partner_services_skip_reason`, `partner_city_value` |
| `Partner_Services = 165` вместо 45 | город не распознан как Лодзь (кириллица/диакритика/токен `lodz`) | `components.is_lodz`, `partner_city_source` |
| `VAT_8` не равен сумме `VAT_8_*` | независимое округление итога и платформ | сравнение с допуском 0.02 |
| `Fuel` меньше/больше ожидаемого | топливо делится на число владельцев машины в момент; `divisor = NULL` — строка пропущена | `components.fuel*`, `vehicles`, `cell_statuses.fuel_boundary_at`, `driver_transitions` |
| `Cash_Flow` не равен сумме проводок | из суммы периода исключены «ДТП» и «Ведомость»; добавлена «Ведомость» прошлой ведомости | `payload.Cash_Flow`, `components.cash_flow` |
| `Actually_issued` отличается от ручного итога | категория «Ведомость» неактивна (`is_active = 0`) или её имя/регистр/пробелы не совпали | `driver_financial_item_categories` |
| `statement` пуст/не равен прошлой «Ведомости» | нет предыдущей ведомости (`period_end_date < startDate`), либо следующая ещё не пересчитана после изменения проводки | `payload.statement`, `carryStatementToNextReport` |
| `balance` не равен `Salary` | ручное/историческое значение `balance` сохраняется при обновлении | колонка `balance` |
| `Multiple_Commission = true`, но суммы не делятся | куски варианта не покрывают рабочие даты или нет 2+ пересечений | `components.variant_slices`, `Option_Details` |

## Сверка и проверка SQL

Все примеры ниже — MySQL 8.0. Общие переменные:

```sql
SET @driver_id = 123;
SET @start = '2026-06-01';
SET @end   = '2026-06-07';
```

### 1. Арифметика плоских колонок и `payload`

Проверяет внутренние равенства `gross_profit`, `cash`, `cashless`, `salary`, `total`. Допуск `±0.02` (иногда `±0.03`) из-за независимого округления; большее расхождение — повод копать в `components`.

```sql
SELECT
    id,
    driver_id,
    period_start_date,
    period_end_date,
    salary,
    total,
    gross_profit,
    cash,
    vat_8,
    rental_price,
    partner_services,
    fuel,
    mileage_penalty,
    CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.Commission_Brutto')), '0')
         AS DECIMAL(12,2)) AS commission_brutto,
    ROUND(gross_profit - (gross_profit_uber + gross_profit_freenow + gross_profit_bolt), 2) AS diff_gross,
    ROUND(cash - (cash_uber + cash_freenow + cash_bolt), 2)                                   AS diff_cash,
    ROUND(gross_profit_uber - (cash_uber + cashless_uber), 2)                                 AS diff_uber_gross,
    ROUND(cashless - (cashless_uber + cashless_freenow + cashless_bolt), 2)                   AS diff_cashless,
    ROUND(salary - (gross_profit - rental_price - partner_services - vat_8), 2)               AS diff_salary,
    ROUND(total - (gross_profit - cash - vat_8 - commission_brutto
                   - rental_price - fuel - mileage_penalty - partner_services), 2)           AS diff_total,
    ROUND((salary - total) - (cash + commission_brutto + fuel + mileage_penalty), 2)          AS diff_identity
FROM zoho_driver_profit_reports
WHERE driver_id = @driver_id
  AND period_start_date BETWEEN @start AND @end
ORDER BY period_start_date, id;
```

Ожидаемые значения: все `diff_*` в пределах `-0.03..+0.03`. Если `diff_salary`/`diff_total` стабильно не нулевые — проверьте, что колонка `rental_price` действительно равна `components.rental_for_period` (а не недельному тарифу).

### 2. Проверка исходных сумм сводок

Сравнение рассчитанных выше значений с данными сводок за тот же период (для Uber — конец периода `+1 день`):

```sql
SELECT
    (SELECT COALESCE(SUM(net_earnings), 0)
     FROM zoho_uber_summaries
     WHERE driver_id = @driver_id AND report_type = 'Еженедельный'
       AND report_start_date = @start
       AND report_end_date = DATE_ADD(@end, INTERVAL 1 DAY)) AS uber_net,
    (SELECT ABS(COALESCE(SUM(cash_gross_earnings), 0))
     FROM zoho_uber_summaries
     WHERE driver_id = @driver_id AND report_type = 'Еженедельный'
       AND report_start_date = @start
       AND report_end_date = DATE_ADD(@end, INTERVAL 1 DAY)) AS uber_cash,
    (SELECT COALESCE(SUM(net_earnings), 0)
     FROM zoho_freenow_summaries
     WHERE driver_id = @driver_id AND report_type = 'Еженедельный'
       AND report_start_date = @start AND report_end_date = @end) AS freenow_net,
    (SELECT ABS(COALESCE(SUM(cash_gross_earnings), 0))
     FROM zoho_freenow_summaries
     WHERE driver_id = @driver_id AND report_type = 'Еженедельный'
       AND report_start_date = @start AND report_end_date = @end) AS freenow_cash,
    (SELECT COALESCE(SUM(net_earnings), 0)
     FROM zoho_bolt_secret_summaries
     WHERE driver_id = @driver_id AND report_type = 'Еженедельный'
       AND report_start_date = @start AND report_end_date = @end) AS bolt_net,
    (SELECT ABS(COALESCE(SUM(collected_cash), 0))
     FROM zoho_bolt_secret_summaries
     WHERE driver_id = @driver_id AND report_type = 'Еженедельный'
       AND report_start_date = @start AND report_end_date = @end) AS bolt_cash;
```

Если в `zoho_freenow_summaries` колонки `net_earnings`/`gross_earnings`/`cash_gross_earnings` пустые, а значения лежат в `payload`, используйте `COALESCE(колонка, CAST(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.имя_поля')) AS DECIMAL(12,2)))`.

### 3. Рабочие дни против `worked_days` в ведомости

```sql
WITH RECURSIVE dates AS (
    SELECT @start AS d
    UNION ALL
    SELECT DATE_ADD(d, INTERVAL 1 DAY) FROM dates WHERE d < @end
),
worked AS (
    SELECT DISTINCT dates.d
    FROM dates
    JOIN cell_statuses cs
      ON cs.client_id = @driver_id
     AND cs.category = 'drivers'
     AND cs.start_date <= dates.d
     AND cs.end_date >= dates.d
    JOIN statuses s ON s.id = cs.status_id AND s.category = 'drivers'
    WHERE COALESCE(s.is_transition, 0) <> 1
      AND LOWER(TRIM(s.name)) IN
          ('о','o','0','работает','робота','працює','працюе','work','working')
)
SELECT
    (SELECT COUNT(*) FROM worked) AS worked_days_calc,
    r.id,
    r.worked_days AS worked_days_report,
    r.worked_days - (SELECT COUNT(*) FROM worked) AS diff
FROM zoho_driver_profit_reports r
WHERE r.driver_id = @driver_id
  AND r.period_start_date = @start
  AND r.period_end_date = @end;
```

`worked_days_calc` должно совпасть с `worked_days_report`; при расхождении проверьте: привязку `client_id` (это `drivers.id`), `category = 'drivers'`, `is_transition`, точный регистр/буквы в названии статуса, а также пересечение `start_date/end_date` с периодом.

### 4. «Ведомость» (`Actually_issued`) и `statement`

```sql
WITH issued AS (
    SELECT
        r.id AS report_id,
        ROUND(COALESCE(SUM(
            CASE
                WHEN i.amount < 0 THEN i.amount
                WHEN i.type = 'fine' AND i.amount > 0 THEN -i.amount
                ELSE i.amount
            END
        ), 0), 2) AS issued_calc
    FROM zoho_driver_profit_reports r
    LEFT JOIN (
        SELECT fi.*
        FROM driver_financial_items fi
        JOIN driver_financial_item_categories c ON c.id = fi.category_id
        WHERE c.is_active = 1
          AND LOWER(TRIM(c.name)) = 'ведомость'
    ) i ON i.driver_id = r.driver_id
       AND i.accrual_date BETWEEN r.period_start_date AND r.period_end_date
    WHERE r.driver_id = @driver_id
    GROUP BY r.id
)
SELECT
    r.id,
    r.period_start_date,
    r.period_end_date,
    r.actually_issued,
    i.issued_calc,
    ROUND(r.actually_issued - i.issued_calc, 2) AS diff_issued,
    JSON_UNQUOTE(JSON_EXTRACT(r.payload, '$.statement')) AS payload_statement,
    p.actually_issued AS prev_actually_issued,
    CASE WHEN p.id IS NULL THEN NULL ELSE ROUND(-ABS(p.actually_issued), 2) END AS statement_calc
FROM zoho_driver_profit_reports r
JOIN issued i ON i.report_id = r.id
LEFT JOIN zoho_driver_profit_reports p
  ON p.id = (
      SELECT p2.id
      FROM zoho_driver_profit_reports p2
      WHERE p2.driver_id = r.driver_id
        AND p2.period_end_date < r.period_start_date
      ORDER BY p2.period_end_date DESC, p2.id DESC
      LIMIT 1
  )
WHERE r.driver_id = @driver_id
ORDER BY r.period_start_date, r.id;
```

Ожидания:
- `diff_issued = 0`;
- `statement_calc` = `-ABS(предыдущей actually_issued)` (при наличии предыдущей ведомости);
- `payload_statement` (число или `null`) сравнивается с `statement_calc`. Если после изменения проводок прошлой ведомости `statement` текущей не обновился — проверьте, что вызывался `syncCashFlowForAccrualDate` / `carryStatementToNextReport`.

### 5. Топливо: `Fuel`, `Orlen`, `UTA`

```sql
SELECT
    id,
    period_start_date,
    period_end_date,
    fuel AS column_fuel,
    CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.Fuel')), '0') AS DECIMAL(12,2)) AS payload_fuel,
    CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.Orlen')), '0') AS DECIMAL(12,2)) AS payload_orlen,
    CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.UTA')), '0') AS DECIMAL(12,2)) AS payload_uta,
    CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(components, '$.fuel_orlen')), '0') AS DECIMAL(12,2)) AS comp_orlen,
    CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(components, '$.fuel_uta')), '0') AS DECIMAL(12,2)) AS comp_uta,
    ROUND(
        CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(components, '$.fuel_orlen')), '0') AS DECIMAL(12,2))
      + CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(components, '$.fuel_uta')), '0') AS DECIMAL(12,2))
      - CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.Fuel')), '0') AS DECIMAL(12,2)), 2) AS diff_orlen_uta
FROM zoho_driver_profit_reports
WHERE driver_id = @driver_id
  AND period_start_date BETWEEN @start AND @end
ORDER BY period_start_date;
```

`column_fuel` и `payload_fuel` должны совпадать; `diff_orlen_uta = 0` (в пределах 0.01). Отсутствие ключа `Orlen`/`UTA` в `payload` означает 0.

Детализация исходных строк топлива за период (по машинам водителя; для точного делителя смотрите `components`/логику `fuelDivisorForDriverAtMoment`):

```sql
SELECT fuel_source, vehicle_id, car_number, transaction_date, transaction_at, total
FROM (
    SELECT 'orlen' AS fuel_source, vehicle_id, car_number, transaction_date, transaction_at, total
    FROM orlen_fuel_card_consumptions
    WHERE transaction_date BETWEEN @start AND @end
    UNION ALL
    SELECT 'uta' AS fuel_source, vehicle_id, car_number, transaction_date, transaction_at, total
    FROM uta_fuel_card_consumptions
    WHERE transaction_date BETWEEN @start AND @end
) f
WHERE f.vehicle_id IN (101, 102) -- подставьте машины периода
ORDER BY f.transaction_date, f.transaction_at, f.fuel_source;
```

### 6. Мульти-вариант в сохранённой ведомости

```sql
SELECT
    id,
    driver_id,
    period_start_date,
    period_end_date,
    variant_zoho_id,
    JSON_UNQUOTE(JSON_EXTRACT(payload, '$.Multiple_Commission')) AS multiple_commission,
    JSON_UNQUOTE(JSON_EXTRACT(payload, '$.Option_Details')) AS option_details,
    JSON_LENGTH(JSON_EXTRACT(components, '$.variant_slices')) AS slices_count,
    CAST(JSON_UNQUOTE(JSON_EXTRACT(components, '$.commission_percent')) AS DECIMAL(10,2)) AS commission_percent
FROM zoho_driver_profit_reports
WHERE driver_id = @driver_id
  AND period_start_date = @start
  AND period_end_date = @end;
```

`multiple_commission` в JSON хранится как `true`/`false` (или `1`/`0` в зависимости от драйвера JSON). `slices_count >= 2` соответствует мульти-варианту.

### 7. Все проводки водителя за период (для ручной сверки статей)

```sql
SELECT
    i.id,
    i.accrual_date,
    i.type,
    i.amount,
    c.name AS category_name,
    c.is_active,
    i.comment,
    CASE
        WHEN i.amount < 0 THEN i.amount
        WHEN i.type = 'fine' AND i.amount > 0 THEN -i.amount
        ELSE i.amount
    END AS signed_amount
FROM driver_financial_items i
LEFT JOIN driver_financial_item_categories c ON c.id = i.category_id
WHERE i.driver_id = @driver_id
  AND i.accrual_date BETWEEN @start AND @end
ORDER BY i.accrual_date, i.id;
```

### 8. Дубли и пропуски

```sql
-- Дубли по ключу ведомости (должно быть 0 строк)
SELECT driver_id, period_start_date, period_end_date, COUNT(*) AS cnt
FROM zoho_driver_profit_reports
GROUP BY driver_id, period_start_date, period_end_date
HAVING COUNT(*) > 1;

-- Водители с включёнными ведомостями и их последняя ведомость
SELECT
    d.id AS driver_id,
    TRIM(CONCAT(COALESCE(d.first_name, ''), ' ', COALESCE(d.last_name, ''))) AS driver_name,
    COUNT(r.id) AS reports_total,
    MAX(r.period_end_date) AS last_period_end
FROM drivers d
LEFT JOIN zoho_driver_profit_reports r ON r.driver_id = d.id
WHERE d.enable_reports = 1
GROUP BY d.id, d.first_name, d.last_name
ORDER BY last_period_end DESC;
```

### 9. Проверка маппинга внешних ID и `uber_payments`

```sql
-- Внешние ID водителя
SELECT platform, external_id, zoho_id
FROM driver_platform_ids
WHERE driver_id = @driver_id
ORDER BY platform, external_id;

-- Есть ли платежи Uber, не привязанные ни к одному driver_id, но с UUID водителя
SELECT COUNT(*) AS unassigned_matching_rows
FROM uber_payments up
WHERE up.period_start_date = @start
  AND up.period_end_date = DATE_ADD(@end, INTERVAL 1 DAY)
  AND up.driver_id IS NULL
  AND up.driver_uuid IN (
      SELECT external_id FROM driver_platform_ids
      WHERE driver_id = @driver_id AND platform = 'uber'
  );
```

Такие строки могут быть присвоены по имени (см. раздел 4) — проверяйте `sumUberIncomeFeeForDriver()`/`DriverProfitCalcScope`, а не только `driver_id`.

### Быстрый чек-лист приёмки новой ведомости

1. `worked_days` совпадает с календарём (запрос 3).
2. `gross_profit = gross_profit_uber + gross_profit_freenow + gross_profit_bolt` (запрос 1).
3. `salary` и `total` сходятся по формулам с допуском 0.02 (запрос 1).
4. `Actually_issued` и `statement` сходятся с проводками и прошлой ведомостью (запрос 4).
5. `Fuel = Orlen + UTA` (запрос 5), топливо положительное в БД.
6. В Zoho ушли: `Actually_issued`, отрицательные `Fuel`/`Mileage_Penalty`, `statement = -ABS(...)`, `Commission_Brutto`; поля `Actually_Issued` в Zoho нет.
7. `balance` не перетёрт, если уже был заполнен; `previous_balance` взят из прошлой ведомости.

---

## Где смотреть код и миграции

### Код расчёта

| Файл | Что там |
|---|---|
| `Oazis-Park/app/Services/Zoho/DriverProfitReportService.php` | основной расчёт `calculateForDriver()`, `upsertReportForDriver()`, топливо, `Cash_Flow`, статьи, «Ведомость», перенос `statement`, отправка в Zoho |
| `Oazis-Park/app/Services/Zoho/DriverProfitCalcScope.php` | пакетная загрузка сводок, `uber_payments`, рабочих дней, машин, вариантов, прошлых ведомостей; правила фильтрации |
| `Oazis-Park/app/Services/WorkVariants/WeekVariantSplit.php` | деление недели по нескольким вариантам (доли дней, аренда, НДС, флаги, фонд) |
| `Oazis-Park/app/Services/WorkVariants/DriverWorkVariantHistoryService.php` | выбор интервала варианта водителя на дату/период, фолбэк на `driver_work_variants` |
| `Oazis-Park/app/Services/WorkVariants/WorkVariantOptionHistoryService.php` | выбор условий из `work_variant_option_periods` и наложение на снимок интервала водителя |
| `Oazis-Park/app/Services/Fuel/FuelConsumptionReader.php` | объединённое чтение Orlen + UTA |
| `Oazis-Park/app/Services/Zoho/DriverInsuranceFundService.php` | чтение/запись `Contacts.Insurance_Fund`, `snapshot()`, `applyItemChange()`, парные проводки |
| `Oazis-Park/app/Services/Drivers/DriverAccessFlags.php` | проверка `drivers.enable_reports` |
| `Oazis-Park/app/Services/Zoho/DriverProfitStatementExplainService.php` | человекочитаемое объяснение строк ведомости (полезно для разбора) |

### Миграции, задающие схему и поля

| Миграция | Что добавляет |
|---|---|
| `2025_10_28_000001_create_uber_payments_table.php` | `uber_payments` (включая `income_fee`, `driver_uuid`, периоды) |
| `2026_01_20_000002_add_metrics_to_zoho_freenow_summaries_table.php` | поля метрик FreeNow (`gross_earnings`, `cash_gross_earnings`, `report_mileage`) |
| `2026_01_20_000003_add_metrics_to_zoho_bolt_secret_summaries_table.php` | поля метрик Bolt (`gross_earnings`, `cash_gross_earnings`, `report_mileage`) |
| `2026_02_19_000001_create_zoho_driver_profit_reports_table.php` | таблица ведомостей и её плоские колонки |
| `2026_05_26_050100_create_driver_financial_items_table.php` | `driver_financial_items`, `driver_financial_item_categories`, ответственные |
| `2026_09_14_000001_create_driver_work_variant_periods_table.php` | история вариантов водителя |
| `2026_09_14_000002_add_commission_flags_to_work_variants_table.php` | флаги `apply_partner_services`, `apply_brutto_commission`, `insurance_fund_target` |
| `2026_09_15_000001_add_option_snapshot_to_driver_work_variant_periods_table.php` | снимок условий в `driver_work_variant_periods` |
| `2026_09_15_000002_create_work_variant_option_periods_table.php` | история условий варианта в каталоге |
| `2026_09_24_000001_add_apply_mileage_correction_to_work_variants.php` | `apply_mileage_correction` |
| `2026_10_02_000001_add_enable_flags_to_drivers_table.php` | `enable_calendar`, `enable_reports` |
| `2026_10_08_120000_allow_multiple_driver_platform_ids.php` | нормализованная `driver_platform_ids`, уникальность/индексы |
| `2026_10_15_120000_add_fuel_boundary_times.php` | `cell_statuses.fuel_boundary_at`, `driver_transitions.departed_at` |
| `2026_10_23_120000_mark_statement_category_as_system.php` | `driver_financial_item_categories.is_system`, пометка «Ведомость» |
| `2026_12_16_100000_create_uta_fuel_tables.php` | `uta_fuel_card_consumptions`, `uta_fuel_cards` |

Дополнительно в `docs` есть [database-schema-analytics.md](database-schema-analytics.md) — обзор таблиц и связей, и этот файл — детальные формулы и проверки.

### Подключение и запуск

Локально в docker БД обычно доступна как `oazis_shared` (сервис `oazis_mysql-dev`, порт 3306). Пример запуска SQL из консоли:

```bash
mysql -h 127.0.0.1 -P 3306 -u <user> -p oazis_shared
```

Либо через `docker exec -it <mysql_container> mysql -u<user> -p<password> oazis_shared`.

> SQL-примеры в документе написаны под MySQL 8 и логику кода на 24.12.2026. Перед использованием на рабочей базе сверьте имена колонок и наличие миграций; проверка на живом инстансе в текущем окружении не выполнялась (Docker в среде недоступен).

