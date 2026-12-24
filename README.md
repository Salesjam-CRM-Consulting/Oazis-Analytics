# Схема БД Oazis (для аналитики)

MySQL одна на оба бэкенда: **Oazis-Park** (интеграции, Zoho, агрегаторы) и **Oazis-Car-Fleet** (календарь парка). Подключение в docker: `oazis_mysql-dev`, порт 3306.

> **Расчёт ведомости (кратко):** формулы, топливо, мульти-вариант, `Cash_Flow`, страховой фонд и SQL-проверки — в разделе [Как считается ведомость](#как-считается-ведомость-кратко).

Актуальность: миграции в репо, **сентябрь 2026**; расчёт ведомости — **декабрь 2026**.

Служебное и секреты сюда не входят: `jobs`, `failed_jobs`, токены, `freenow_settings`, пароли в `bolt_secret_accounts`, `uber_orders`, `uber_zoho_orders` (legacy по поездкам, в отчётах не участвуют).

Деньги везде `DECIMAL`; валюта по рынку (`country` / `city` строки).

### Откуда попадают данные

| Источник | Как грузим | Куда в БД (основное) |
|----------|------------|----------------------|
| **Uber** | Excel/CSV в виджете `imports/widgets/uber` (ручная загрузка, API Uber нет) | `uber_payments`, `uber_drivers_activity`, `uber_drivers` |
| **Orlen** | файлы в виджете `imports/widgets/orlen` | `orlen_fuel_cards`, `orlen_fuel_card_consumptions` |
| **UTA** | импорт файла UTA (`UtaImportController`) | `uta_fuel_cards`, `uta_fuel_card_consumptions` |
| **Bolt** | API Bolt Secret | `bolt_secret_orders`, `bolt_secret_drivers`, `zoho_bolt_secret_summaries` |
| **FreeNow** | API | `freenow_drivers`, `zoho_freenow_summaries` |
| **Wialon** | API | `wialon_units`, метрики `report_*` в `zoho_*_summaries` |

Таблица `uber_orders` в миграциях есть, в аналитике **не используем** (поездки по Uber из файлов в отчёты не кладём).

---

## Оглавление

1. [Как устроены данные](#как-устроены-данные)
2. [Ядро: водители и машины](#ядро-водители-и-машины)
3. [Маппинг платформ и Zoho](#маппинг-платформ-и-zoho)
4. [Uber](#uber)
5. [Bolt](#bolt)
6. [FreeNow](#freenow)
7. [Сводки в Zoho Trips](#сводки-в-zoho-trips)
8. [Ведомости и премии/штрафы](#ведомости-и-премииштрафы)
9. [Как считается ведомость (кратко)](#как-считается-ведомость-кратко)
10. [Топливо Orlen](#топливо-orlen)
11. [Календарь парка (Car Fleet)](#календарь-парка-car-fleet)
12. [Телематика и смена авто](#телематика-и-смена-авто)
13. [Примеры SQL](#примеры-sql)
14. [Где смотреть изменения схемы](#где-смотреть-изменения-схемы)

---

## Как устроены данные

```mermaid
flowchart TB
    subgraph manual["Виджет импорта файлов"]
        UF["Uber: xlsx<br/>отчёты"]
        OF["Orlen: карты<br/>и списания"]
    end

    subgraph api["API"]
        BA["Bolt Secret"]
        FA["FreeNow"]
        WA["Wialon"]
    end

    subgraph db["MySQL"]
        UP["uber_payments /<br/>uber_drivers_<br/>activity"]
        ORL["orlen_fuel_card_<br/>consumptions"]
        BO["bolt_secret_<br/>orders"]
        FN["zoho_freenow_<br/>summaries"]
        SM["zoho_uber_summaries /<br/>zoho_bolt_secret_<br/>summaries"]
        PR["zoho_driver_<br/>profit_reports"]
    end

    subgraph crm["Zoho CRM"]
        ZT["Trips"]
        ZR["Client_Reports"]
    end

    UF --> UP
    OF --> ORL
    BA --> BO
    BA --> SM
    FA --> FN
    FA --> SM
    WA --> SM
    UP --> SM
    ORL --> PR
    SM --> ZT
    PR --> ZR
```

Главный ключ аналитики: **`drivers.id`**. Внешние ID Uber/Bolt/FreeNow в таблицах-маппинге. В Zoho: `zoho_drivers.zoho_id`, `zoho_record_id` в сводках и ведомостях.

```mermaid
erDiagram
    drivers {
        bigint id PK
        varchar full_name
        varchar country
        varchar city
        varchar status
    }
    vehicles {
        bigint id PK
        varchar reg_number
        int board_number
        varchar country
        decimal rental_price
    }
    zoho_drivers {
        bigint id PK
        varchar zoho_id UK
        bigint driver_id FK
    }
    drivers ||--o| zoho_drivers : driver_id
    drivers ||--o{ driver_vehicle_assignments : driver_id
    vehicles ||--o{ driver_vehicle_assignments : vehicle_id
    drivers ||--o{ zoho_driver_profit_reports : driver_id
    drivers ||--o{ driver_financial_items : driver_id
```

---

## Ядро: водители и машины

### `drivers`

| Поле | Тип | NULL | Ключ | Комментарий |
|------|-----|------|------|-------------|
| `id` | BIGINT UNSIGNED | нет | PK | внутренний ID |
| `first_name` | VARCHAR | да | | |
| `last_name` | VARCHAR | да | | |
| `full_name` | VARCHAR | да | | удобно для отчётов |
| `email` | VARCHAR | да | | |
| `phone` | VARCHAR | да | | |
| `country` | VARCHAR | да | | |
| `city` | VARCHAR | да | | |
| `status` | VARCHAR | да | | статус в парке |
| `created_at` | TIMESTAMP | да | | |
| `updated_at` | TIMESTAMP | да | | |

Гранулярность: 1 строка = 1 водитель.

---

### `vehicles`

| Поле | Тип | NULL | Ключ | Комментарий |
|------|-----|------|------|-------------|
| `id` | BIGINT UNSIGNED | нет | PK | |
| `model` | VARCHAR | да | | |
| `brand` | VARCHAR | да | | |
| `type_ownership` | VARCHAR | да | | |
| `year` | YEAR | да | | |
| `reg_number` | VARCHAR | да | | госномер |
| `board_number` | INT | да | | борт, календарь Car Fleet |
| `country` | VARCHAR | да | | |
| `city` | VARCHAR | да | | |
| `status` | VARCHAR | да | | |
| `rental_price` | DECIMAL(10,2) | да | | аренда на уровне авто |
| `created_at` | TIMESTAMP | да | | |
| `updated_at` | TIMESTAMP | да | | |

Гранулярность: 1 строка = 1 машина.

---

### `driver_vehicle_assignments`

Связь «сейчас на этой машине». История: `driver_vehicle_usage_periods`, `driver_transitions`, `zoho_vehicle_history`.

| Поле | Тип | NULL | Ключ |
|------|-----|------|------|
| `id` | BIGINT UNSIGNED | нет | PK |
| `driver_id` | BIGINT UNSIGNED | нет | FK → `drivers.id` CASCADE |
| `vehicle_id` | BIGINT UNSIGNED | нет | FK → `vehicles.id` CASCADE |
| `created_at` | TIMESTAMP | да | |
| `updated_at` | TIMESTAMP | да | |

```mermaid
erDiagram
    drivers ||--o{ driver_vehicle_assignments : driver_id
    vehicles ||--o{ driver_vehicle_assignments : vehicle_id
    drivers ||--o{ driver_vehicle_usage_periods : driver_id
    vehicles ||--o{ driver_vehicle_usage_periods : vehicle_id
    driver_transitions ||--o| driver_vehicle_usage_periods : source_transition_id
```

---

### `driver_vehicle_usage_periods`

| Поле | Тип | NULL | Ключ | Комментарий |
|------|-----|------|------|-------------|
| `id` | BIGINT UNSIGNED | нет | PK | |
| `driver_id` | BIGINT UNSIGNED | нет | FK, IDX | |
| `vehicle_id` | BIGINT UNSIGNED | нет | FK, IDX | |
| `source_transition_id` | BIGINT UNSIGNED | да | FK | из `driver_transitions` |
| `started_at` | DATETIME | нет | IDX | начало |
| `ended_at` | DATETIME | да | IDX | NULL = ещё на машине |
| `created_at` | TIMESTAMP | да | | |
| `updated_at` | TIMESTAMP | да | | |

Гранулярность: 1 строка = интервал «водитель X на машине Y».

---

### `work_variants`

| Поле | Тип | NULL | Ключ |
|------|-----|------|------|
| `id` | BIGINT UNSIGNED | нет | PK |
| `variant_number` | VARCHAR | нет | UQ |
| `rental_price` | DECIMAL(10,2) | нет | default 0 |
| `commission_percent` | DECIMAL(5,2) | нет | default 0 |
| `created_at` | TIMESTAMP | да | |
| `updated_at` | TIMESTAMP | да | |

### `driver_work_variants`

Денормализованный **текущий** вариант (интервал из `driver_work_variant_periods`, покрывающий сегодня). Его же отдаём в Zoho `Contacts.Work_Variant`.

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `driver_id` | BIGINT | FK, **UQ** (один текущий вариант на водителя) |
| `work_variant_id` | BIGINT | FK → `work_variants` |
| `created_at`, `updated_at` | TIMESTAMP | |

### `driver_work_variant_periods`

История вариантов. 1 строка = непрерывный интервал, интервалы одного водителя **не пересекаются**; `end_date IS NULL` — «по настоящее время». Правится из календаря (сайдбар / страница `/drivers/{id}/work-variants`), из Zoho (смена `Work_Variant` у контакта → новый интервал с сегодня) и из ведомости (смена варианта в Client_Reports → интервал на период ведомости). Логика: `App\Services\WorkVariants\DriverWorkVariantHistoryService` (одинаковый файл в Park и Car-Fleet).

| Поле | Тип | NULL | Ключ | Комментарий |
|------|-----|------|------|-------------|
| `id` | BIGINT | нет | PK | |
| `driver_id` | BIGINT | нет | FK, IDX | |
| `work_variant_id` | BIGINT | нет | FK → `work_variants` | |
| `start_date` | DATE | нет | IDX | |
| `end_date` | DATE | да | IDX | NULL = открыт |
| `source` | VARCHAR(32) | да | | `calendar`, `page`, `zoho`, `report`, `backfill`, `import` |
| `comment` | TEXT | да | | |
| `created_at`, `updated_at` | TIMESTAMP | да | | |

Вариант для ведомости за период берётся как интервал с максимальным перекрытием периода (при равенстве — более поздний); если истории нет — текущий из `driver_work_variants`.

Вариант на дату:

```sql
SELECT wv.*
FROM driver_work_variant_periods p
JOIN work_variants wv ON wv.id = p.work_variant_id
WHERE p.driver_id = 123
  AND p.start_date <= '2026-03-05'
  AND (p.end_date IS NULL OR p.end_date >= '2026-03-05')
ORDER BY p.start_date DESC
LIMIT 1;
```

### `zoho_work_variants`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `zoho_id` | VARCHAR | |
| `work_variant_id` | BIGINT | FK → `work_variants` |
| `created_at`, `updated_at` | TIMESTAMP | |

---

## Маппинг платформ и Zoho

```mermaid
flowchart TB
    d["drivers.id"]
    d --> ud["uber_drivers.<br/>driver_uuid"]
    d --> bd["bolt_secret_drivers.<br/>bolt_driver_id"]
    d --> fd["freenow_drivers.<br/>freenow_id"]
    d --> zd["zoho_drivers.<br/>zoho_id"]
    d --> zv["zoho_vehicles.<br/>zoho_id"]
```

### `zoho_drivers`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `zoho_id` | VARCHAR | ID в CRM |
| `driver_id` | BIGINT | FK → `drivers`, CASCADE |
| `created_at`, `updated_at` | TIMESTAMP | |

### `zoho_vehicles`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `vehicle_id` | BIGINT | FK → `vehicles`, CASCADE |
| `zoho_id` | VARCHAR | |
| `created_at`, `updated_at` | TIMESTAMP | |

### `zoho_driver_vehicle_links`

Связь в модуле Zoho ClientsVehicles.

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `driver_id` | BIGINT | FK, **UQ** с `vehicle_id` |
| `vehicle_id` | BIGINT | FK |
| `zoho_id` | VARCHAR | ID записи в Zoho |
| `created_at`, `updated_at` | TIMESTAMP | |

### `uber_drivers`

| Поле | Тип | Ключ | Комментарий |
|------|-----|------|-------------|
| `id` | BIGINT | PK | |
| `driver_uuid` | VARCHAR | | UUID Uber |
| `country` | VARCHAR | | |
| `city` | VARCHAR | | рынок |
| `driver_id` | BIGINT | FK | → `drivers` |
| `created_at`, `updated_at` | TIMESTAMP | | |

### `bolt_secret_drivers`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `account_id` | BIGINT | |
| `company_id` | BIGINT | |
| `bolt_driver_id` | BIGINT | **UQ** с account+company |
| `first_name`, `last_name`, `full_name` | VARCHAR | |
| `driver_id` | BIGINT | FK, IDX |
| `created_at`, `updated_at` | TIMESTAMP | |

### `freenow_drivers`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `freenow_id` | BIGINT | **UQ** |
| `public_id` | VARCHAR | |
| `first_name`, `last_name`, `full_name` | VARCHAR | |
| `status` | VARCHAR | |
| `online` | BOOLEAN | default false |
| `email`, `phone` | VARCHAR | |
| `country`, `city` | VARCHAR | |
| `company_id` | VARCHAR(100) | IDX с config |
| `config_id` | BIGINT | |
| `config_name` | VARCHAR(100) | |
| `driver_id` | BIGINT | FK |
| `created_at`, `updated_at` | TIMESTAMP | |

### Справочник Bolt (только безопасные поля): `bolt_secret_accounts`

Для срезов по `account_id` / `company_id` в заказах и сводках.

| Поле | Тип | Комментарий |
|------|-----|-------------|
| `id` | BIGINT | PK |
| `name` | VARCHAR | |
| `company_id` | VARCHAR | fleet owner |
| `country`, `city` | VARCHAR | |
| `created_at`, `updated_at` | TIMESTAMP | |

Не выгружать: `username`, `password`, `refresh_token`, `device_*`.

---

## Uber

Данные только из **виджета импорта** (Park, `api/imports/widgets/uber`). Прямого API Uber нет.

Типичная цепочка в UI: Drivers → Drivers Activity → Trips Activity → Vehicles → **Payments** (финальный шаг пишет в БД). Файлы xlsx, период в имени файла обычно `YYYYMMDD-YYYYMMDD` (неделя пн–пн).

| Шаг виджета | Что в файле | Таблицы после импорта |
|-------------|-------------|------------------------|
| Drivers | список водителей Uber | `uber_drivers` (+ связь с `drivers`) |
| Drivers Activity | активность за период | `uber_drivers_activity` |
| Trips Activity | поездки (промежуточно во фронте) | в БД поездки **не** сохраняем |
| Vehicles | машины из отчёта | обновление `vehicles` при маппинге |
| Payments | выплаты / начисления | `uber_payments` |

Для отчётов по Uber опирайтесь на `uber_payments`, `uber_drivers_activity` и сводку `zoho_uber_summaries`, не на поездки построчно.

```mermaid
erDiagram
    uber_drivers {
        bigint id PK
        varchar driver_uuid
        bigint driver_id FK
    }
    uber_payments {
        bigint id PK
        varchar driver_uuid
        date period_start_date
        date period_end_date
        decimal paid_to_you
    }
    uber_drivers_activity {
        bigint id PK
        varchar driver_uuid
        int completed_trips
        date period_start
    }
    zoho_uber_summaries {
        bigint driver_id FK
        date report_start_date
        decimal gross_earnings
    }
    drivers ||--o| uber_drivers : driver_id
    uber_drivers ||--o{ uber_payments : driver_uuid
    uber_drivers ||--o{ uber_drivers_activity : driver_uuid
    drivers ||--o{ zoho_uber_summaries : driver_id
```

### `uber_payments`

| Поле | Тип | NULL | Комментарий |
|------|-----|------|-------------|
| `id` | BIGINT | нет | PK |
| `driver_id` | BIGINT | да | FK, IDX |
| `driver_uuid` | VARCHAR | да | |
| `driver_first_name` | VARCHAR | да | |
| `driver_last_name` | VARCHAR | да | |
| `ride_uuid` | VARCHAR | да | IDX, может быть пустым на агрегатах |
| `description` | TEXT | да | |
| `paid_to_you` | DECIMAL(10,2) | да | итог «выплачено вам» |
| `income` | DECIMAL(10,2) | да | |
| `income_fee` | DECIMAL(10,2) | да | |
| `income_taxes` | DECIMAL(10,2) | да | |
| `income_split_fee` | DECIMAL(10,2) | да | |
| `income_fee_tax` | DECIMAL(10,2) | да | |
| `income_base_fee` | DECIMAL(10,2) | да | |
| `income_fee_adjustment` | DECIMAL(10,2) | да | |
| `income_service_fee` | DECIMAL(10,2) | да | |
| `income_service_fee_adjustment` | DECIMAL(10,2) | да | |
| `income_cancellation_fee` | DECIMAL(10,2) | да | |
| `income_reservation_fee` | DECIMAL(10,2) | да | |
| `income_multiplier_fee` | DECIMAL(10,2) | да | |
| `income_priority_fee` | DECIMAL(10,2) | да | |
| `income_wait_time_fee` | DECIMAL(10,2) | да | |
| `income_late_cancellation_fee` | DECIMAL(10,2) | да | |
| `income_fee_correction` | DECIMAL(10,2) | да | |
| `income_general_tax` | DECIMAL(10,2) | да | |
| `income_service_fee_tax` | DECIMAL(10,2) | да | |
| `income_tip` | DECIMAL(10,2) | да | чаевые |
| `income_quest_bonus` | DECIMAL(10,2) | да | |
| `income_referral_bonus` | DECIMAL(10,2) | да | |
| `income_boost_plus` | DECIMAL(10,2) | да | |
| `income_promotion` | DECIMAL(10,2) | да | |
| `cash_payment` | DECIMAL(10,2) | да | |
| `airport_fee_refund` | DECIMAL(10,2) | да | |
| `fee_tax` | DECIMAL(10,2) | да | |
| `bank_transfer` | DECIMAL(10,2) | да | |
| `cash_rounding_adjustment` | DECIMAL(10,2) | да | |
| `lost_item_return` | DECIMAL(10,2) | да | |
| `income_uber_pets_surcharge` | DECIMAL(10,2) | да | |
| `country` | VARCHAR | да | |
| `city` | VARCHAR | да | |
| `period_start_date` | DATE | да | |
| `period_end_date` | DATE | да | |
| `created_at`, `updated_at` | TIMESTAMP | да | |

**UQ:** (`driver_uuid`, `city`, `country`, `period_start_date`, `period_end_date`).

Гранулярность: чаще 1 строка на водителя + период + город (не всегда 1 ride_uuid).

---

### `uber_drivers_activity`

| Поле | Тип | NULL | Ключ |
|------|-----|------|------|
| `id` | BIGINT | нет | PK |
| `driver_uuid` | VARCHAR | нет | IDX |
| `driver_first_name` | VARCHAR | да | |
| `driver_last_name` | VARCHAR | да | |
| `completed_trips` | INT | да | |
| `online_time_minutes` | INT | да | |
| `trip_time_minutes` | INT | да | |
| `country` | VARCHAR | да | |
| `city` | VARCHAR | да | |
| `period_start` | DATE | да | **UQ** часть |
| `period_end` | DATE | да | **UQ** часть |
| `created_at`, `updated_at` | TIMESTAMP | да | |

**UQ:** (`driver_uuid`, `city`, `country`, `period_start`, `period_end`).

---

## Bolt

Заказы и водители тянутся **по API** Bolt Secret (фоновые джобы Park). Сводки считаются и уходят в `zoho_bolt_secret_summaries`.

```mermaid
flowchart LR
    API["Bolt Secret API"] --> ord["bolt_secret_<br/>orders"]
    API --> drv["bolt_secret_<br/>drivers"]
    acc["bolt_secret_<br/>accounts"] --> ord
    drv --> d["drivers"]
    ord --> sum["zoho_bolt_secret_<br/>summaries"]
    d --> sum
```

### `bolt_secret_orders`

| Поле | Тип | NULL | Комментарий |
|------|-----|------|-------------|
| `id` | BIGINT | нет | PK |
| `account_id` | BIGINT | нет | IDX с company |
| `company_id` | BIGINT | нет | |
| `driver_id` | VARCHAR | да | ID в Bolt |
| `driver_name` | VARCHAR | да | |
| `driver` | JSON | да | сырой объект водителя |
| `external_driver_id` | BIGINT | да | IDX, → `drivers` если сматчили |
| `external_vehicle_id` | BIGINT | да | IDX, → `vehicles` |
| `car_reg_number` | VARCHAR | да | |
| `car_model` | VARCHAR | да | |
| `created` | TIMESTAMP | да | |
| `fare_finalised` | TIMESTAMP | да | |
| `created_by` | VARCHAR | да | |
| `status` | VARCHAR | да | |
| `category` | VARCHAR | да | |
| `arrived_to_pickup` | TIMESTAMP | да | |
| `arrived_to_destinations` | JSON | да | |
| `pickup_duration` | INT | да | сек |
| `ride_duration` | INT | да | сек |
| `distance` | DECIMAL(10,3) | да | км |
| `price` | DECIMAL(12,2) | да | |
| `tip` | DECIMAL(12,2) | да | |
| `payment_method` | VARCHAR | да | |
| `booking_fee` | DECIMAL(12,2) | да | |
| `toll_fee` | DECIMAL(12,2) | да | |
| `cancellation_fee` | DECIMAL(12,2) | да | |
| `drivers_phone` | VARCHAR | да | |
| `partner_identifier` | VARCHAR | да | |
| `order_type` | VARCHAR | да | |
| `route` | JSON | да | |
| `created_at`, `updated_at` | TIMESTAMP | да | |

Гранулярность: 1 заказ Bolt = 1 строка (без составного UQ в миграции, дедуп на уровне импорта).

---

## FreeNow

**API** FreeNow. Отдельной таблицы заказов нет: агрегаты в `zoho_freenow_summaries` (+ `payload`), водители в `freenow_drivers` (см. [маппинг](#маппинг-платформ-и-zoho)).

---

## Сводки в Zoho Trips

Общая логика: период + `driver_id` + `report_type` + метрики + `payload` (полный JSON расчёта).

```mermaid
flowchart TB
    subgraph period["Ключ периода"]
        ps["report_start_date"]
        pe["report_end_date"]
        rt["report_type"]
    end
    period --> u["zoho_uber_<br/>summaries"]
    period --> b["zoho_bolt_secret_<br/>summaries"]
    period --> f["zoho_freenow_<br/>summaries"]
    u --> zt["Zoho Trips"]
    b --> zt
    f --> zt
```

### `zoho_uber_summaries`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `country` | VARCHAR(64) | **UQ** часть |
| `city` | VARCHAR(128) | **UQ** часть |
| `driver_id` | BIGINT | **UQ** часть |
| `report_type` | VARCHAR(32) | **UQ** часть |
| `report_start_date` | DATE | **UQ** часть |
| `report_end_date` | DATE | **UQ** часть |
| `zoho_record_id` | VARCHAR(64) | IDX |
| `trips_count` | INT UNSIGNED | |
| `gross_earnings` | DECIMAL(12,2) | |
| `cash_gross_earnings` | DECIMAL(12,2) | |
| `net_earnings` | DECIMAL(12,2) | |
| `commission` | DECIMAL(12,2) | |
| `rider_tips` | DECIMAL(12,2) | |
| `cancellation_fee` | DECIMAL(12,2) | |
| `booking_fee` | DECIMAL(12,2) | |
| `toll_fee` | DECIMAL(12,2) | |
| `report_mileage` | DECIMAL(12,2) | Wialon |
| `report_grade` | DECIMAL(8,2) | |
| `report_violations` | INT UNSIGNED | |
| `report_penalty` | DECIMAL(12,2) | |
| `duration` | INT UNSIGNED | сек |
| `payload` | JSON | |
| `created_at`, `updated_at` | TIMESTAMP | |

---

### `zoho_bolt_secret_summaries`

| Поле | Тип | Комментарий |
|------|-----|-------------|
| `id` | BIGINT | PK |
| `account_id` | BIGINT | nullable |
| `company_id` | BIGINT | nullable |
| `driver_id` | BIGINT | |
| `report_type` | VARCHAR(32) | |
| `report_start_date`, `report_end_date` | DATE | |
| `zoho_record_id` | VARCHAR(64) | |
| `trips_count` | INT | |
| `gross_earnings` | DECIMAL(12,2) | общие |
| `cash_gross_earnings` | DECIMAL(12,2) | |
| `net_earnings` | DECIMAL(12,2) | |
| `commission` | DECIMAL(12,2) | |
| `rider_tips` | DECIMAL(12,2) | |
| `cancellation_fee` | DECIMAL(12,2) | |
| `booking_fee` | DECIMAL(12,2) | |
| `toll_fee` | DECIMAL(12,2) | |
| `kilometers_km` | DECIMAL(12,2) | Bolt |
| `in_app_gross_earnings` | DECIMAL(12,2) | |
| `collected_cash` | DECIMAL(12,2) | |
| `campaign_earnings` | DECIMAL(12,2) | |
| `expense_reimbursements` | DECIMAL(12,2) | |
| `cancellation_fees` | DECIMAL(12,2) | |
| `toll_fees` | DECIMAL(12,2) | |
| `booking_fees` | DECIMAL(12,2) | |
| `total_fees` | DECIMAL(12,2) | |
| `commission_fees` | DECIMAL(12,2) | |
| `refund_to_riders` | DECIMAL(12,2) | |
| `other_fees` | DECIMAL(12,2) | |
| `projected_payout` | DECIMAL(12,2) | |
| `eph_gross` | DECIMAL(12,2) | |
| `eph_net` | DECIMAL(12,2) | |
| `report_mileage` | DECIMAL(12,2) | Wialon |
| `report_grade` | DECIMAL(8,2) | |
| `report_violations` | INT | |
| `report_penalty` | DECIMAL(12,2) | |
| `duration` | INT | |
| `payload` | JSON | |
| `created_at`, `updated_at` | TIMESTAMP | |

**UQ (актуальный):** (`driver_id`, `report_type`, `report_start_date`, `report_end_date`).

---

### `zoho_freenow_summaries`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `config_name` | VARCHAR(100) | **UQ** часть |
| `company_id` | VARCHAR(100) | **UQ** часть |
| `config_id` | BIGINT | |
| `driver_id` | BIGINT | **UQ** часть |
| `report_type` | VARCHAR(32) | **UQ** часть |
| `report_start_date`, `report_end_date` | DATE | **UQ** часть |
| `zoho_record_id` | VARCHAR(64) | IDX |
| `trips_count` | INT | |
| `gross_earnings` | DECIMAL(12,2) | |
| `cash_gross_earnings` | DECIMAL(12,2) | |
| `net_earnings` | DECIMAL(12,2) | |
| `commission` | DECIMAL(12,2) | |
| `rider_tips` | DECIMAL(12,2) | |
| `cancellation_fee` | DECIMAL(12,2) | |
| `booking_fee` | DECIMAL(12,2) | |
| `toll_fee` | DECIMAL(12,2) | |
| `report_mileage` | DECIMAL(12,2) | |
| `report_grade` | DECIMAL(8,2) | |
| `report_violations` | INT | |
| `report_penalty` | DECIMAL(12,2) | |
| `duration` | INT | |
| `payload` | JSON | |
| `created_at`, `updated_at` | TIMESTAMP | |

---

## Ведомости и премии/штрафы

```mermaid
erDiagram
    zoho_driver_profit_reports {
        bigint driver_id FK
        date period_start_date
        date period_end_date
        decimal salary
        decimal gross_profit_uber
        decimal gross_profit_bolt
        decimal gross_profit_freenow
    }
    driver_financial_items {
        bigint driver_id FK
        varchar type
        decimal amount
        date accrual_date
    }
    driver_financial_item_categories {
        bigint id PK
        varchar name
    }
    drivers ||--o{ zoho_driver_profit_reports : driver_id
    drivers ||--o{ driver_financial_items : driver_id
    driver_financial_item_categories ||--o{ driver_financial_items : category_id
```

### `zoho_driver_profit_reports`

Ведомость (Client_Reports в Zoho). 1 строка на водителя и период.

| Поле | Тип | Комментарий |
|------|-----|-------------|
| `id` | BIGINT | PK |
| `driver_id` | BIGINT | FK → `drivers`, **UQ** с датами |
| `driver_zoho_id` | VARCHAR(32) | IDX |
| `period_start_date` | DATE | |
| `period_end_date` | DATE | |
| `uber_report_end_date` | DATE | сдвиг конца Uber |
| `zoho_record_id` | VARCHAR(32) | IDX |
| `calc_uid` | VARCHAR(64) | |
| `name` | VARCHAR | |
| `period` | VARCHAR(64) | строка вида `YYYY-MM-DD - YYYY-MM-DD` |
| `salary` | DECIMAL(12,2) | |
| `balance` | DECIMAL(12,2) | |
| `actually_issued` | DECIMAL(12,2) | фактическая выдача |
| `fuel` | DECIMAL(12,2) | топливо в ведомости |
| `total` | DECIMAL(12,2) | |
| `gross_profit` | DECIMAL(12,2) | итого |
| `gross_profit_uber` | DECIMAL(12,2) | |
| `gross_profit_freenow` | DECIMAL(12,2) | |
| `gross_profit_bolt` | DECIMAL(12,2) | |
| `cash` | DECIMAL(12,2) | |
| `cash_uber`, `cash_freenow`, `cash_bolt` | DECIMAL(12,2) | |
| `cashless` | DECIMAL(12,2) | |
| `cashless_uber`, `cashless_freenow`, `cashless_bolt` | DECIMAL(12,2) | |
| `vat_8` | DECIMAL(12,2) | |
| `vat_8_uber`, `vat_8_freenow`, `vat_8_bolt` | DECIMAL(12,2) | |
| `variant_zoho_id` | VARCHAR(32) | |
| `rental_price` | DECIMAL(12,2) | |
| `partner_services` | DECIMAL(12,2) | |
| `commission_percent` | DECIMAL(6,2) | |
| `worked_days` | SMALLINT UNSIGNED | |
| `rental_for_period` | DECIMAL(12,2) | |
| `mileage_km` | DECIMAL(10,2) | |
| `mileage` | INT UNSIGNED | округлённый пробег в Zoho |
| `mileage_penalty` | DECIMAL(12,2) | |
| `payload` | JSON | полный расчёт |
| `components` | JSON | |
| `sources` | JSON | откуда цифры |
| `vehicles` | JSON | машины в периоде |
| `created_at`, `updated_at` | TIMESTAMP | |

**UQ:** (`driver_id`, `period_start_date`, `period_end_date`).

---

### `driver_financial_item_categories`

| Поле | Тип | Комментарий |
|------|-----|-------------|
| `id` | BIGINT | PK |
| `name` | VARCHAR | |
| `applicable_type` | VARCHAR(20) | `bonus`, `fine`, `both` |
| `description` | TEXT | |
| `is_active` | BOOLEAN | |
| `created_at`, `updated_at` | TIMESTAMP | |

**UQ:** (`name`, `applicable_type`).

### `driver_financial_item_subcategories`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `category_id` | BIGINT | FK, **UQ** с name |
| `name` | VARCHAR | |
| `description` | TEXT | |
| `is_active` | BOOLEAN | |
| `created_at`, `updated_at` | TIMESTAMP | |

### `driver_financial_item_responsibles`

| Поле | Тип |
|------|-----|
| `id` | BIGINT PK |
| `name` | VARCHAR |
| `email`, `phone` | VARCHAR |
| `is_active` | BOOLEAN |
| `meta` | JSON |
| `created_at`, `updated_at` | TIMESTAMP |

### `driver_financial_items`

| Поле | Тип | Комментарий |
|------|-----|-------------|
| `id` | BIGINT | PK |
| `driver_id` | BIGINT | FK, IDX с датой |
| `vehicle_id` | BIGINT | FK, nullable |
| `category_id` | BIGINT | FK, nullable |
| `subcategory_id` | BIGINT | FK, nullable |
| `responsible_id` | BIGINT | FK, nullable |
| `type` | VARCHAR(20) | `bonus` / `fine` |
| `bonus_subtype` | VARCHAR(20) | `regular` / `correction` |
| `amount` | DECIMAL(12,2) | |
| `comment` | TEXT | |
| `responsible_name` | VARCHAR | дубль для отчёта |
| `accrual_date` | DATE | дата начисления |
| `meta` | JSON | |
| `created_at`, `updated_at` | TIMESTAMP | |

---

## Как считается ведомость (кратко)

Одна строка `zoho_driver_profit_reports` = **водитель + период** (`driver_id`, `period_start_date`, `period_end_date`), даты включительно, обычно неделя. В сводках `report_type = 'Еженедельный'`; у Uber конец периода сдвинут на `+1 день` (`report_end_date` / `uber_report_end_date` / `uber_payments.period_end_date = end + 1`). Если у водителя `drivers.enable_reports = 0`, ведомость пропускается (`skipped`).

### Входные суммы по платформам

| Платформа | `Gross_Profit_*` | `Cash_*` | `gross_earning_*` (только база 1%) |
|---|---|---|---|
| Uber | `round(Cash_Uber + round(SUM(net_earnings), 2), 2)` | `ABS(SUM(cash_gross_earnings))` | `SUM(uber_payments.income_fee)` за `[start, end+1]` |
| FreeNow | `SUM(net_earnings)` | `ABS(SUM(cash_gross_earnings))` | `SUM(gross_earnings)` |
| Bolt | `SUM(net_earnings)` | `ABS(SUM(collected_cash))` | `SUM(gross_earnings)` |

- По FreeNow пустые колонки заменяются значениями из `payload` (`net_earnings`, `gross_earnings`, `cash_gross_earnings`).
- `Gross_Profit = Gross_Profit_Uber + Gross_Profit_Freenow + Gross_Profit_Bolt`; `Cash = Cash_Uber + Cash_Freenow + Cash_Bolt`.
- `cashless_* = max(0, gross - cash)` (для Uber `cashless_uber = round(uberNet, 2)`); `cashless` — их сумма.
- `gross_earning_uber` не равен `Gross_Profit_Uber`: это `income_fee` из `uber_payments`, он идёт только в базу 1% (`Commission_Brutto`). Так же `gross_earnings` FreeNow/Bolt не входят в `Gross_Profit_*`.
- `Trips_* = SUM(trips_count)`, `Mileage = round(max(report_mileage) по трём сводкам)`, `mileage_km` — исходный дробный максимум.

### Рабочие дни, вариант и удержания

- `worked_days` — число уникальных дат из `cell_statuses` + `statuses` (`category = 'drivers'`, не переход, рабочие статусы: `о`, `o`, `0`, `работает`, `робота`, `працює`, `працюе`, `work`, `working`). Ячейки обрезаются границами периода и объединяются.
- Если рабочих дней нет: `ApplyWorkCharges = false`, все рабочие удержания (`VAT_8*`, `Rental_Price`, `Partner_Services`, `Commission_Brutto`, `Mileage_Penalty`) = `0`.
- Вариант на период: `driver_work_variant_periods` с максимальным пересечением; при равенстве — более поздний. Нет истории — фолбэк на `driver_work_variants`.
- Условия варианта: собственные `own_*` поля интервала водителя приоритетнее каталога `work_variant_option_periods`; `0`/`false` — валидные значения, каталог заполняет только `NULL`.
- Аренда: `rentalForPeriod = round(worked_days * rentalPerDay, 2)`, `rentalPerDay = rental_weekly / 7`. Ставка из варианта, иначе из `vehicles.rental_price` основной машины.
- `Partner_Services`: при `applyWorkCharges && флаг && gross > 0 && trips > 0`; Лодзь — `45`, иначе `165`.
- `Commission_Brutto`: только в Лодзи при флаге; `round(grossEarningTotal * 1%, 2)`.
- `VAT_8 = round(grossProfit * commissionPercent / 100, 2)` (аналогично `VAT_8_*` по платформам), только при рабочих днях.
- Пробег: если `mileageKm > 2500`, то `ratio = (mileageKm - 2500) / 500`, `blocks = ceil(ratio)` (точное целое даёт ближайшее целое, минимум 1), `Mileage_Penalty = blocks * 100`; при флаге `apply_mileage_correction` и рабочих днях.

```text
Salary = round(Gross_Profit - Rental_Price - Partner_Services - VAT_8, 2)
Total  = round(Gross_Profit - Cash - VAT_8 - Commission_Brutto
               - Rental_Price - Fuel - Mileage_Penalty - Partner_Services, 2)
```

Контроль: `Salary - Total = Cash + Commission_Brutto + Fuel + Mileage_Penalty` (с точностью до центов).

### Неделя с несколькими вариантами

Если неделю пересекают `>= 2` интервала `driver_work_variant_periods`, включается мульти-вариант (`Multiple_Commission = true`, `Option_Details`, `components.variant_slices`). Рабочие даты распределяются по кускам: `days_i` на вариант `i`, доля `days_i / worked_days`.

```text
Rental_Price        = round(Σ(days_i * price_i / 7), 2)
commission_percent  = round(Σ(days_i * pct_i) / worked_days, 2)
VAT_8_*             = round(Σ(gross_* * days_i / worked_days * pct_i / 100), 2)
VAT_8               = round(Σ(grossProfit * days_i / worked_days * pct_i / 100), 2)
Partner_Services    = round(fee(city) * partner_days / worked_days, 2)
Commission_Brutto   = round(grossEarningTotal * 1% * brutto_days / worked_days, 2)
Mileage_Penalty     = round(базовый штраф * mileage_days / worked_days, 2)
```

`commission_percent` — средневзвешенный процент для справки; НДС в мульти-варианте округляется один раз после суммирования долей по кускам.

### Топливо Orlen + UTA

- Источник: `orlen_fuel_card_consumptions` + `uta_fuel_card_consumptions`, фильтр `transaction_date BETWEEN start AND end`; по машинам периода (`vehicle_id`), а если машин нет — по `car_number` из `vehicles`.
- Момент заправки: для Orlen — из `payload` (`dateOfTransaction`, `timeOfTransaction` и др., таймзона `Europe/Warsaw`), иначе `transaction_at`, иначе полночь `transaction_date`; для UTA — `transaction_at`.
- Строка делится **по каждой операции отдельно**: `assigned = round(total / divisor, 2)`; `Fuel = Orlen + UTA`. Если `divisor = NULL` (водитель в этот момент машиной не владел), строка пропускается.
- Делитель — число владельцев машины на момент заправки. Приоритет: календарь (`cell_statuses` + `statuses`, не переход и не увольнение), точные времена `fuel_boundary_at` / `driver_transitions.departed_at` и `effective_at`, затем `driver_vehicle_usage_periods`; при отсутствии календаря — usage-периоды, старый фолбэк — `1`. OTP-доли отбрасываются, если есть обычные водители; уволенный владеет машиной только до `fuel_boundary_at`.
- В БД `Fuel`, `Orlen`, `UTA` положительные; `Orlen`/`UTA` в `payload` добавляются только если не `0`.

### Проводки, `Cash_Flow`, «Ведомость» и фонд

Знак проводки: если `amount < 0` — как есть; если `type = 'fine'` и `amount > 0` — `-amount`; иначе `amount`.

- Именованные статьи (`Traffic_Accident`, `Franchise_Expansion`, `Award`, `Fines`, `Cash_Deposit`) считаются только по активным категориям (`is_active = 1`), сравнение `LOWER(TRIM(name))`: `дтп`, `пополнение франшизы`, `премия`, `штраф`, `внесение наличных`.
- `Cash_Flow` = все проводки периода, **кроме** категорий `дтп` и `ведомость` (активность категории не важна), **плюс** подписанная «Ведомость» предыдущей ведомости. Предыдущая ищется по `period_end_date < start`, сортировка `period_end_date DESC, id DESC`.
- `Actually_issued` = подписанная сумма активной статьи «Ведомость» за текущий период.
- `payload.statement = -ABS(Actually_issued предыдущей ведомости)` или `null`; при сохранении переносится на следующую ведомость.
- `previous_balance = prev.balance ?? prev.salary`; `balance` существующей строки не перетирается, для новой = `Salary`.
- Страховой фонд `Insurance_Fund` хранится в Zoho CRM (`Contacts`), в MySQL только снимок в JSON. `target` — из варианта (в мульти-варианте средневзвешенный), `fact` — текущий фонд, `delta = target - fact`, `action = charge/refund/ok` (порог `0.005`). На `Salary`/`Total` фонд не влияет. Проводки «ДТП» уменьшают фонд на `ABS(amount)`, «Пополнение франшизы» увеличивают; для одиночного изменения «ДТП» создаётся парная проводка «Пополнение франшизы» (`Авто: ДТП → фонд`).

### Хранение, знаки и Zoho

- Плоские колонки — для отчётов; полный снимок — в `payload`, промежуточные значения — в `components`, счётчики строк — в `sources`, машины — в `vehicles`.
- `payload` и `components` — основной источник проверки: `Commission_Brutto`, `Cash_Flow`, статьи, `Trips_*`, `Multiple_Commission`, снимок фонда отдельными колонками не хранятся.
- В Zoho `Fuel`, `Orlen`, `UTA`, `Mileage_Penalty` уходят отрицательными (`negatePositiveCurrency` / `-abs`); `statement` всегда `-ABS(...)` или `null`; `Actually_Issued` перед отправкой удаляется, остаётся `Actually_issued`. После изменения проводок пересчитываются статьи/`Cash_Flow`/`statement` и отправляются с `trigger: workflow`.

### SQL-проверки

```sql
SET @driver_id = 123;
SET @start = '2026-06-01';
SET @end   = '2026-06-07';

-- 1. Арифметика ведомости (допуск ±0.02 из-за независимого округления)
SELECT
    id, salary, total, gross_profit, cash, vat_8, rental_price, partner_services, fuel, mileage_penalty,
    CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.Commission_Brutto')), '0') AS DECIMAL(12,2)) AS commission_brutto,
    ROUND(salary - (gross_profit - rental_price - partner_services - vat_8), 2) AS diff_salary,
    ROUND(total - (gross_profit - cash - vat_8 - commission_brutto
                   - rental_price - fuel - mileage_penalty - partner_services), 2) AS diff_total,
    ROUND((salary - total) - (cash + commission_brutto + fuel + mileage_penalty), 2) AS diff_identity
FROM zoho_driver_profit_reports
WHERE driver_id = @driver_id
  AND period_start_date = @start AND period_end_date = @end;

-- 2. Рабочие дни по календарю
WITH RECURSIVE dates AS (
    SELECT @start AS d
    UNION ALL
    SELECT DATE_ADD(d, INTERVAL 1 DAY) FROM dates WHERE d < @end
)
SELECT COUNT(DISTINCT dates.d) AS worked_days_calc
FROM dates
JOIN cell_statuses cs
  ON cs.client_id = @driver_id AND cs.category = 'drivers'
 AND cs.start_date <= dates.d AND cs.end_date >= dates.d
JOIN statuses s ON s.id = cs.status_id AND s.category = 'drivers'
WHERE COALESCE(s.is_transition, 0) <> 1
  AND LOWER(TRIM(s.name)) IN ('о','o','0','работает','робота','працює','працюе','work','working');

-- 3. Ведомость и statement по прошлой ведомости
WITH prev AS (
    SELECT id, period_start_date, period_end_date, actually_issued
    FROM zoho_driver_profit_reports
    WHERE driver_id = @driver_id AND period_end_date < @start
    ORDER BY period_end_date DESC, id DESC
    LIMIT 1
)
SELECT
    r.id,
    r.actually_issued,
    JSON_UNQUOTE(JSON_EXTRACT(r.payload, '$.statement')) AS payload_statement,
    CASE WHEN p.id IS NULL THEN NULL ELSE ROUND(-ABS(p.actually_issued), 2) END AS statement_calc
FROM zoho_driver_profit_reports r
LEFT JOIN prev p ON 1 = 1
WHERE r.driver_id = @driver_id
  AND r.period_start_date = @start AND r.period_end_date = @end;
```

Полная логика расчёта — в `Oazis-Park/app/Services/Zoho/DriverProfitReportService.php`; пакетная загрузка — `DriverProfitCalcScope.php`; мульти-вариант — `WorkVariants/WeekVariantSplit.php`; топливо — `Fuel/FuelConsumptionReader.php`; страховой фонд — `Zoho/DriverInsuranceFundService.php`.

---

## Топливо Orlen

**Ручная загрузка файлов** в виджете `imports/widgets/orlen` (карты и списания). API Orlen в схеме нет.

```mermaid
flowchart LR
    W["Виджет Orlen<br/>xlsx"] --> cards["orlen_fuel_<br/>cards"]
    W --> cons["orlen_fuel_card_<br/>consumptions"]
    vehicles["vehicles"] --> cards
    vehicles --> cons
    cards --> zc["zoho_orlen_fuel_<br/>cards"]
    cons --> zcc["zoho_orlen_fuel_<br/>cards_consumption"]
```

### `orlen_fuel_cards`

| Поле | Тип | Комментарий |
|------|-----|-------------|
| `id` | BIGINT | PK |
| `country`, `city` | VARCHAR | |
| `card_number` | VARCHAR | |
| `vehicle_id` | BIGINT | FK → `vehicles` |
| `status` | VARCHAR | |
| `card_type` | VARCHAR | |
| `limit_type` | VARCHAR | |
| `car_type` | VARCHAR | |
| `card_end_date` | DATE | |
| `contract_date` | DATE | |
| `contract_number` | VARCHAR | |
| `company_number` | VARCHAR | |
| `car_reg_number` | VARCHAR | |
| `mpk` | VARCHAR | |
| `company_blocking` | VARCHAR | |
| `blocking` | VARCHAR | |
| `date_of_blocking` | DATE | |
| `add_requirements` | VARCHAR | |
| `add_data1`, `add_data2` | VARCHAR | |
| `id_emitent` | VARCHAR | |
| `payload` | JSON | |
| `created_at`, `updated_at` | TIMESTAMP | |

### `orlen_fuel_card_consumptions`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `card_id` | BIGINT | FK, IDX |
| `card_number` | VARCHAR | IDX |
| `transaction_id` | VARCHAR | **UQ** |
| `transaction_date` | DATE | |
| `transaction_at` | DATETIME | точное время |
| `vehicle_id` | BIGINT | FK, IDX |
| `car_number` | VARCHAR | |
| `vehicle_type` | VARCHAR | |
| `ean` | VARCHAR | |
| `product` | VARCHAR | |
| `quantity_taken` | DECIMAL(12,2) | литры |
| `price` | DECIMAL(12,2) | |
| `total` | DECIMAL(12,2) | сумма |
| `city`, `country` | VARCHAR | |
| `payload` | JSON | |
| `created_at`, `updated_at` | TIMESTAMP | |

### `zoho_orlen_fuel_cards` / `zoho_orlen_fuel_cards_consumption`

Маппинг в Zoho (опечатка в колонке `fueld_card_id` в миграции, в БД так и есть).

| Таблица | Поля |
|---------|------|
| `zoho_orlen_fuel_cards` | `id`, `zoho_id`, `fueld_card_id` → `orlen_fuel_cards.id` |
| `zoho_orlen_fuel_cards_consumption` | `id`, `zoho_id`, `fueld_card_id`, `transaction_id` |

---

## Календарь парка (Car Fleet)

```mermaid
flowchart TB
    v["vehicles"] --> cs["cell_statuses"]
    d["drivers"] --> cs
    st["statuses"] --> cs
    cs --> tr["driver_transitions"]
    tr --> up["driver_vehicle_<br/>usage_periods"]
```

### `statuses`

| Поле | Тип |
|------|-----|
| `id` | BIGINT PK |
| `name` | VARCHAR |
| `color` | VARCHAR |
| `category` | VARCHAR |
| `is_transition` | BOOLEAN |
| `created_at`, `updated_at` | TIMESTAMP |

### `cell_statuses`

| Поле | Тип | FK |
|------|-----|-----|
| `id` | BIGINT | PK |
| `start_date`, `end_date` | DATE | |
| `car_id` | BIGINT | → `vehicles` |
| `client_id` | BIGINT | → `drivers` (водитель в ячейке) |
| `category` | VARCHAR | |
| `status_id` | BIGINT | → `statuses` |
| `created_at`, `updated_at` | TIMESTAMP | |

IDX: по `car_id` + датам, по `car_id` + `client_id`.

### `driver_transitions`

| Поле | Тип | Комментарий |
|------|-----|-------------|
| `id` | BIGINT | PK |
| `cell_status_id` | BIGINT | **UQ**, FK → `cell_statuses` |
| `driver_id` | BIGINT | FK, IDX |
| `from_car_id` | BIGINT | FK → `vehicles` |
| `to_car_id` | BIGINT | FK → `vehicles` |
| `from_car_board_number_snapshot` | VARCHAR | борт «откуда» |
| `to_car_board_number_snapshot` | VARCHAR | борт «куда» |
| `start_date`, `end_date` | DATE | |
| `effective_at` | DATETIME | фактическое время |
| `created_at`, `updated_at` | TIMESTAMP | |

### `crm_car_statuses`

| Поле | Тип | FK |
|------|-----|-----|
| `id` | BIGINT | PK |
| `date` | DATE | |
| `status_id` | BIGINT | → `statuses` |
| `car_id` | BIGINT | → `vehicles` |

### `crm_client_statuses`

| Поле | Тип | FK |
|------|-----|-----|
| `id` | BIGINT | PK |
| `date` | DATE | |
| `client_id` | BIGINT | → `drivers` |
| `status_id` | BIGINT | → `statuses` |

---

## Телематика и смена авто

### `wialon_units`

Справочник машин из **API Wialon** (`wialon_id`, `name`).

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `wialon_id` | BIGINT UNSIGNED | **UQ** |
| `name` | VARCHAR | nm из API, часто борт + номер |
| `created_at`, `updated_at` | TIMESTAMP | |

Пробег и штрафы в аналитике: колонки `report_mileage`, `report_grade`, `report_violations`, `report_penalty`, `duration` в `zoho_uber_summaries` / `zoho_bolt_secret_summaries` / `zoho_freenow_summaries` (подтягиваются при расчёте сводок).

### `zoho_vehicle_history`

| Поле | Тип | Ключ |
|------|-----|------|
| `id` | BIGINT | PK |
| `zoho_id` | VARCHAR | **UQ** |
| `driver_id` | BIGINT | FK, IDX |
| `from_vehicle_id` | BIGINT | FK |
| `to_vehicle_id` | BIGINT | FK, nullable |
| `start_date` | DATE | |
| `end_date` | DATE | nullable |
| `created_at`, `updated_at` | TIMESTAMP | |

---

## Примеры SQL

Водитель со всеми внешними ID:

```sql
SELECT
    d.id,
    d.full_name,
    zd.zoho_id,
    ud.driver_uuid,
    bsd.bolt_driver_id,
    fn.freenow_id
FROM drivers d
LEFT JOIN zoho_drivers zd ON zd.driver_id = d.id
LEFT JOIN uber_drivers ud ON ud.driver_id = d.id
LEFT JOIN bolt_secret_drivers bsd ON bsd.driver_id = d.id
LEFT JOIN freenow_drivers fn ON fn.driver_id = d.id
WHERE d.id = 123;
```

Ведомость + сводки Uber/Bolt/FreeNow на тот же период:

```sql
SELECT
    r.period_start_date,
    r.period_end_date,
    r.salary,
    r.gross_profit,
    u.gross_earnings AS uber_gross,
    b.gross_earnings AS bolt_gross,
    f.gross_earnings AS fn_gross
FROM zoho_driver_profit_reports r
LEFT JOIN zoho_uber_summaries u
    ON u.driver_id = r.driver_id
   AND u.report_start_date = r.period_start_date
   AND u.report_end_date = r.period_end_date
LEFT JOIN zoho_bolt_secret_summaries b
    ON b.driver_id = r.driver_id
   AND b.report_start_date = r.period_start_date
   AND b.report_end_date = r.period_end_date
LEFT JOIN zoho_freenow_summaries f
    ON f.driver_id = r.driver_id
   AND f.report_start_date = r.period_start_date
   AND f.report_end_date = r.period_end_date
WHERE r.period_start_date >= '2026-01-01';
```

Топливо по машине за месяц:

```sql
SELECT
    v.board_number,
    v.reg_number,
    COUNT(*) AS ops,
    SUM(c.total) AS amount,
    SUM(c.quantity_taken) AS liters
FROM orlen_fuel_card_consumptions c
JOIN vehicles v ON v.id = c.vehicle_id
WHERE c.transaction_date >= '2026-05-01'
  AND c.transaction_date < '2026-06-01'
GROUP BY v.id;
```

Премии и штрафы с категориями:

```sql
SELECT
    d.full_name,
    i.accrual_date,
    i.type,
    i.amount,
    c.name AS category,
    s.name AS subcategory
FROM driver_financial_items i
JOIN drivers d ON d.id = i.driver_id
LEFT JOIN driver_financial_item_categories c ON c.id = i.category_id
LEFT JOIN driver_financial_item_subcategories s ON s.id = i.subcategory_id
WHERE i.accrual_date BETWEEN '2026-05-01' AND '2026-05-31';
```

---

## Где смотреть изменения схемы

- `Oazis-Park/database/migrations/`
- `Oazis-Car-Fleet/database/migrations/`

Обновлено: 2026-12-24.
