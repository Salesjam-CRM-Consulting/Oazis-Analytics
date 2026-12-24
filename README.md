# Как устроены данные и как считается ведомость

База одна на два приложения. **Oazis-Park** тянет Uber, Bolt, FreeNow, топливо и считает ведомость. **Oazis-Car-Fleet** ведёт календарь машин и водителей. Zoho CRM получает сводки и готовые ведомости. Исходные цифры лежат в MySQL. В Zoho уже посчитанный результат.

Декабрь 2026.

## Содержание

1. [С чего начать](#1-с-чего-начать)
2. [Откуда берутся данные](#2-откуда-берутся-данные)
3. [Водитель и внешние ID](#3-водитель-и-внешние-id)
4. [Таблицы](#4-таблицы)
5. [Недельные сводки](#5-недельные-сводки)
6. [Как считается ведомость](#6-как-считается-ведомость)
7. [Пример на цифрах](#7-пример-на-цифрах)
8. [Рабочие дни и вариант работы](#8-рабочие-дни-и-вариант-работы)
9. [Топливо](#9-топливо)
10. [Рух коштів и Cash_Flow](#10-рух-коштів-и-cash_flow)
11. [Страховой фонд](#11-страховой-фонд)
12. [Поля ведомости](#12-поля-ведомости)
13. [SQL для сверки](#13-sql-для-сверки)
14. [Где цифры обычно расходятся](#14-где-цифры-обычно-расходятся)

---

## 1. С чего начать

Почти все отчёты крутятся вокруг водителя. Внутренний ключ: `drivers.id`.

Ведомость лежит в `zoho_driver_profit_reports`: одна строка на водителя и период. Период обычно неделя с понедельника по воскресенье, обе даты входят в расчёт.

- Сначала найдите водителя в `drivers`.
- Потом возьмите его ведомость за нужные даты.
- Плоские колонки удобны для выгрузок. Полный расчёт лежит в `payload` и `components`.
- Если у водителя `enable_reports = 0`, ведомость по нему не создаётся.

Суммы в `DECIMAL`, валюта zł. В базе топливо и перепробег хранятся плюсом. В Zoho эти же поля уходят с минусом.

---

## 2. Откуда берутся данные

```mermaid
flowchart LR
    subgraph src["Источники"]
        F["Файлы<br/>Uber, Orlen, UTA"]
        A["API<br/>Bolt, FreeNow, Wialon"]
        P["Парк<br/>календарь, рух коштів, варианты"]
    end

    subgraph db["MySQL"]
        R["Сырые таблицы<br/>uber_payments, orlen_*, uta_*"]
        B["Заказы Bolt<br/>bolt_secret_orders"]
        C["Календарь и касса<br/>cell_statuses, driver_financial_items"]
        S["Недельные сводки<br/>zoho_uber_summaries<br/>zoho_bolt_secret_summaries<br/>zoho_freenow_summaries"]
        V["Ведомость<br/>zoho_driver_profit_reports"]
    end

    Z["Zoho CRM<br/>Trips, Client_Reports"]

    F --> R --> S
    A --> B --> S
    A --> S
    P --> C --> V
    S --> V
    S --> Z
    V --> Z
```

| Источник | Как попадает | Куда смотреть |
|---|---|---|
| Uber | файлы Excel/CSV, прямого API нет | `uber_payments`, `uber_drivers_activity`, `zoho_uber_summaries` |
| Bolt | API Bolt | `bolt_secret_orders`, `zoho_bolt_secret_summaries` |
| FreeNow | API FreeNow | `freenow_drivers`, `zoho_freenow_summaries` |
| Orlen | файлы по картам и списаниям | `orlen_fuel_cards`, `orlen_fuel_card_consumptions` |
| UTA | файл UTA | `uta_fuel_cards`, `uta_fuel_card_consumptions` |
| Wialon | API телематики | `wialon_units` и `report_mileage` в сводках |
| Календарь | Car Fleet | `cell_statuses`, `statuses`, `driver_transitions` |
| Рух коштів | виджет проводок | `driver_financial_items` и категории |

Таблица `uber_orders` в базе есть, в отчётах и ведомости она не участвует. По Uber для денег берите `uber_payments` и недельную сводку.

---

## 3. Водитель и внешние ID

```mermaid
flowchart TB
    D["drivers.id<br/>ФИО, город, enable_reports"]
    D --- Z["zoho_drivers.zoho_id"]
    D --- U["uber_drivers.driver_uuid"]
    D --- B["bolt_secret_drivers.bolt_driver_id"]
    D --- F["freenow_drivers.freenow_id"]
    D --- M["driver_vehicle_assignments"]
    D --- R["zoho_driver_profit_reports"]
```

Один человек в парке может иметь разные ID в Uber, Bolt, FreeNow и Zoho. Связка всегда через `drivers.id`. Имя для сверки слабое: в выгрузках Uber оно иногда длиннее, чем в карточке.

| Таблица | Что хранит | Ключ связи |
|---|---|---|
| `drivers` | карточка водителя парка | `id` |
| `zoho_drivers` | ID контакта в CRM | `driver_id`, `zoho_id` |
| `uber_drivers` | UUID водителя Uber | `driver_id`, `driver_uuid` |
| `bolt_secret_drivers` | ID водителя Bolt | `driver_id`, `bolt_driver_id` |
| `freenow_drivers` | ID водителя FreeNow | `driver_id`, `freenow_id` |
| `vehicles` | машина, борт, госномер | `id` |
| `driver_vehicle_assignments` | кто сейчас на какой машине | `driver_id`, `vehicle_id` |
| `driver_vehicle_usage_periods` | история: водитель на машине с даты по дату | `driver_id`, `vehicle_id` |

---

## 4. Таблицы

### Ядро

| Таблица | Одна строка это | Что внутри |
|---|---|---|
| `drivers` | водитель | ФИО, город, статус, `enable_reports` |
| `vehicles` | машина | борт, госномер, город, `rental_price` |
| `work_variants` | тариф на сегодня | номер варианта, аренда, процент |
| `driver_work_variants` | текущий вариант водителя | один текущий вариант на человека |
| `driver_work_variant_periods` | интервал варианта | какой тариф был на прошлой неделе |
| `work_variant_option_periods` | условия тарифа на даты | аренда и галки, общие для всех на этом варианте |

Условия на интервале водителя важнее общего каталога. Если в периоде поле пустое, берётся каталог. Ноль и выключенная галка считаются заданными значениями.

### Сводки, ведомость, касса

| Таблица | Одна строка это | Что внутри |
|---|---|---|
| `zoho_uber_summaries` | водитель + неделя Uber | нетто, наличные, поездки, пробег |
| `zoho_bolt_secret_summaries` | водитель + неделя Bolt | нетто, `collected_cash`, брутто |
| `zoho_freenow_summaries` | водитель + неделя FreeNow | нетто, брутто, наличные |
| `zoho_driver_profit_reports` | водитель + период ведомости | Salary, Total, касса, аренда, топливо |
| `driver_financial_items` | одна проводка | премия, штраф, ДТП, выдача |
| `driver_financial_item_categories` | статья руху | имя статьи, активна или нет |

### Календарь и топливо

| Таблица | Одна строка это | Что внутри |
|---|---|---|
| `statuses` | статус календаря | имя, категория, признак перехода |
| `cell_statuses` | статус на даты | работал ли водитель, кто был на машине |
| `driver_transitions` | пересадка | с какой машины на какую и в какое время |
| `orlen_fuel_card_consumptions` | заправка Orlen | сумма, литры, машина, дата и время |
| `uta_fuel_card_consumptions` | заправка UTA | сумма, машина, дата и время |

---

## 5. Недельные сводки

Сводка это уже агрегат за неделю. Тип отчёта для ведомости: `Еженедельный`. Пробег, оценка и нарушения в сводку кладутся из Wialon.

| Платформа | Откуда сумма в сводке | Что потом берёт ведомость |
|---|---|---|
| Uber | `paid_to_you` из `uber_payments` | `net_earnings` и `cash_gross_earnings` |
| Uber, брутто для 1% | `income_fee` из `uber_payments` | `gross_earning_uber`, в Gross_Profit не входит |
| Bolt | отчёт заработков Bolt API | `net_earnings`, `collected_cash`, `gross_earnings` |
| FreeNow | отчёт заработков FreeNow API | `net_earnings`, `cash_gross_earnings`, `gross_earnings` |

Если ведомость за 1-7 июня, сводка Uber ищется с 1 июня по 8 июня. Конец периода Uber на день позже. Bolt и FreeNow идут ровно по датам ведомости.

По Uber в сводке обычно так:

- `gross_earnings` = сумма `income`
- `cash_gross_earnings` = сумма `cash_payment`, в ведомости берётся модуль
- `net_earnings` = сумма `paid_to_you`
- `trips_count` = `completed_trips` из `uber_drivers_activity`

По FreeNow пустая колонка может быть заполнена из `payload`. При сверке FreeNow смотрите и колонку, и JSON.

Сейчас синк обычно оставляет одну строку Uber на водителя и неделю. Если в базе ещё лежат старые строки по городам, их сначала сложите.

---

## 6. Как считается ведомость

```mermaid
flowchart TB
    S1["1. Сводки<br/>Uber, Bolt, FreeNow за пн-вс"] --> S2["2. Касса<br/>Gross_Profit и Cash"]
    S2 --> S3["3. Календарь<br/>рабочие дни"]
    S3 --> S4["4. Вариант<br/>аренда, процент, галки"]
    S4 --> S5["5. Удержания<br/>аренда, VAT_8, партнёр, 1%, пробег"]
    S5 --> S6["6. Топливо<br/>Orlen + UTA"]
    S6 --> S7["7. Salary и Total"]
    S7 --> S8["8. Рух коштів<br/>Cash_Flow, статьи, statement"]
```

### Касса приложений

| Поле ведомости | Uber | FreeNow | Bolt |
|---|---|---|---|
| `Gross_Profit_*` | `Cash_Uber + net_earnings` | `net_earnings` | `net_earnings` |
| `Cash_*` | модуль `cash_gross_earnings` | модуль `cash_gross_earnings` | модуль `collected_cash` |
| `cashless_*` | `net_earnings` | Gross_Profit минус Cash, не ниже нуля | так же, как FreeNow |
| `gross_earning_*` | сумма `income_fee` | `gross_earnings` | `gross_earnings` |

```text
Gross_Profit = Gross_Profit_Uber + Gross_Profit_Freenow + Gross_Profit_Bolt
Cash         = Cash_Uber + Cash_Freenow + Cash_Bolt
```

`gross_earning` нужен только для 1% в Лодзи. В Gross_Profit он не входит. По Uber `Gross_Profit_Uber` считается как наличные плюс нетто, поле `gross_earnings` сводки для этой цифры не используется.

### Удержания парка

| Поле | Когда начисляется | Как считается |
|---|---|---|
| `Rental_Price` | есть рабочие дни | аренда недели / 7 * рабочие дни |
| `VAT_8` | есть рабочие дни | Gross_Profit * процент варианта / 100 |
| `Partner_Services` | дни, галка, заработок > 0 и есть поездки | 45 zł в Лодзи, иначе 165 zł |
| `Commission_Brutto` | дни, галка и город Лодзь | 1% от `gross_earning` |
| `Fuel` | есть заправки по машинам недели | Orlen + UTA, доля водителя |
| `Mileage_Penalty` | дни и галка перепробега | после 2500 км по 100 zł за каждые 500 км |

Город для партнёрских услуг и Лодзи берётся из `drivers.city`. Если города нет, из города основной машины. Лодзь ловится по написанию: lodz, łódź, лодзь.

Перепробег:

- берётся максимальный `report_mileage` из трёх сводок
- до 2500 км включительно штраф 0
- 2501-3000 км: 100 zł
- 3001-3500 км: 200 zł
- ровно 3000 км остаётся 100 zł, ровно 3500 км остаётся 200 zł

### Salary и Total

```text
Salary = Gross_Profit - Rental_Price - Partner_Services - VAT_8

Total  = Gross_Profit - Cash - VAT_8 - Commission_Brutto
         - Rental_Price - Fuel - Mileage_Penalty - Partner_Services
```

Salary это доход водителя до вычета наличных, топлива и перепробега. 1% брутто в Salary не входит, он сидит отдельной строкой и уменьшает Total. Страховой фонд Salary и Total не меняет.

```text
Salary - Total = Cash + Commission_Brutto + Fuel + Mileage_Penalty
```

Из-за округления допуск на этой проверке около 0.02 zł.

### Если рабочих дней нет

Тогда аренда, VAT_8, партнёр, 1% брутто и перепробег равны нулю. Касса приложений, топливо, Cash_Flow и статьи руху всё равно считаются.

---

## 7. Пример на цифрах

Водитель в Варшаве, один вариант на всю неделю, 6 рабочих дней, пробег 1800 км.

| Что взяли | Сумма, zł |
|---|---|
| Uber: нетто 1800, наличные 200. Gross_Profit_Uber | 2000 |
| FreeNow: нетто 900, наличные 100 | 900 |
| Bolt: нетто 700, наличные 50 | 700 |
| Gross_Profit | 3600 |
| Cash | 350 |
| Аренда 700 zł в неделю, 6 дней: 700 / 7 * 6 | 600 |
| VAT_8 при 8% | 288 |
| Partner_Services | 165 |
| Commission_Brutto | 0 |
| Fuel | 120 |
| Mileage_Penalty | 0 |

```text
Salary = 3600 - 600 - 165 - 288 = 2547
Total  = 3600 - 350 - 288 - 0 - 600 - 120 - 0 - 165 = 2077

Проверка: 2547 - 2077 = 470 = 350 + 0 + 120 + 0
```

---

## 8. Рабочие дни и вариант работы

Рабочий день берётся из календаря водителей. Смотрим `cell_statuses` с `category = drivers`. Переход не считается. Имя статуса должно быть одним из рабочих: `о`, `o`, `0`, `работает`, `робота`, `працює`, `працюе`, `work`, `working`. Пересекающиеся ячейки склеиваются, день считается один раз.

Вариант на неделю: интервал из `driver_work_variant_periods` с самым большим пересечением с периодом. Если пересечение одинаковое, берётся более поздний. Если истории нет, берётся текущий `driver_work_variants`.

Аренда недели: сначала ставка варианта, если варианта нет, `rental_price` основной машины на конец периода. Дальше ставка делится на 7 и умножается на рабочие дни. Заработок и поездки на аренду не влияют.

### Два варианта за одну неделю

Если неделю пересекают два и больше интервала, включается раздельный расчёт. Рабочие даты разносятся по кускам. Доля куска = дни этого варианта / все рабочие дни.

```text
Rental_Price       = сумма(дни_i * аренда_i / 7)
VAT_8              = Gross_Profit * дни_i / рабочие_дни * процент_i / 100, потом одно округление
Partner_Services   = ставка города * дни с галкой / рабочие дни
Commission_Brutto  = 1% брутто * дни с галкой / рабочие дни, только Лодзь
Mileage_Penalty    = полный штраф * дни с галкой / рабочие дни
```

В ведомости тогда `Multiple_Commission = true`, расшифровка лежит в `Option_Details` и `components.variant_slices`. `commission_percent` в таком случае средневзвешенный, для справки.

---

## 9. Топливо

```mermaid
flowchart LR
    Z["Заправка<br/>Orlen или UTA"] --> O["Отбор<br/>машины недели, дата пн-вс"]
    O --> D["Делитель<br/>кто владел машиной в момент заправки"]
    D --> P["Доля<br/>сумма / число владельцев"]
    P --> F["Fuel = Orlen + UTA"]
```

Берутся заправки Orlen и UTA за даты ведомости по машинам, на которых водитель был в этом периоде. Если машин в периоде нет, топливо пустое. Сумма операции должна быть больше нуля.

Время заправки важно, если машину передавали среди дня. Для Orlen время сначала ищется в `payload`, часовой пояс Варшава. Если времени нет, берётся полночь даты. Для UTA берётся `transaction_at`.

Делитель это число водителей, которые в этот момент владели машиной. Для топлива владельцем считается водитель с любым статусом, кроме перехода и увольнения. Рабочий статус тут не обязателен. Уволенный держит машину только до `fuel_boundary_at`.

Приоритет владельцев:

1. Календарь `cell_statuses`. Точное время: `fuel_boundary_at` и `driver_transitions`.
2. Если календаря нет, `driver_vehicle_usage_periods`.
3. Старый запасной вариант: делитель 1.

Если в момент заправки водитель машиной не владел, строка пропускается.

```text
доля водителя = сумма заправки / число владельцев
Fuel          = сумма долей Orlen + сумма долей UTA
```

В базе `Fuel`, `Orlen` и `UTA` плюсовые. В Zoho эти поля уходят отрицательными.

---

## 10. Рух коштів и Cash_Flow

```mermaid
flowchart LR
    W1["Неделя 1<br/>Cash_Flow без ДТП и Ведомости"] --> I["Неделя 1<br/>статья Ведомость<br/>actually_issued"]
    I --> W2["Неделя 2<br/>Cash_Flow + Ведомость недели 1"]
```

Проводки живут в `driver_financial_items`. Дата проводки: `accrual_date`. Знак такой: если сумма уже отрицательная, оставляем её. Если тип `fine` и сумма положительная, делаем минус. Иначе оставляем плюс.

| Статья в виджете | Поле ведомости | Куда ещё влияет |
|---|---|---|
| ДТП | `Traffic_Accident` | уменьшает фонд, в Cash_Flow не входит |
| Пополнение франшизы | `Franchise_Expansion` | увеличивает фонд, входит в Cash_Flow |
| Премия | `Award` | входит в Cash_Flow |
| Штраф | `Fines` | входит в Cash_Flow |
| Внесение наличных | `Cash_Deposit` | входит в Cash_Flow, фонд не трогает |
| Ведомость | `actually_issued` этой недели | в Cash_Flow этой недели не входит, уходит на следующую |

Именованные статьи считаются только по активным категориям. Сравнение имени без регистра и лишних пробелов. Cash_Flow собирает все проводки периода, кроме ДТП и Ведомости, даже если категория уже выключена. Потом плюсуется Ведомость предыдущей ведомости.

```text
Cash_Flow = проводки недели без ДТП и Ведомости + Ведомость прошлой недели
```

Предыдущая ведомость ищется так: `period_end_date` меньше начала текущей, сначала самая поздняя дата, потом больший `id`. `statement` в Zoho всегда отрицательный: минус модуль выдачи прошлой недели. Если прошлой выдачи не было, `statement` пустой.

`balance` при первом создании равен Salary. Потом его можно править руками, повторный расчёт это поле не затирает. `previous_balance` берётся из `balance` прошлой ведомости, если баланса нет, из её Salary.

---

## 11. Страховой фонд

Живой остаток фонда хранится в Zoho, поле `Contacts.Insurance_Fund`. В MySQL отдельной колонки фонда нет, снимок лежит в JSON ведомости.

| Показатель | Откуда | Смысл |
|---|---|---|
| факт | `Contacts.Insurance_Fund` | сколько сейчас лежит в фонде |
| норма | вариант работы, `Insurance_Fund_Target` | сколько должно быть на этом тарифе |
| разница | норма минус факт | плюс: не хватает, минус: можно вернуть, около нуля: норма |

Фонд меняют две статьи: ДТП уменьшает остаток на модуль суммы, пополнение франшизы увеличивает. Для одиночного ДТП система создаёт парную проводку пополнения франшизы. Ведомость недостачу из зарплаты не добирает. Разница нужна как подсказка, проводкой недели она не является.

---

## 12. Поля ведомости

Для выгрузки обычно хватает плоских колонок `zoho_driver_profit_reports`. Часть цифр живёт только в JSON: `Commission_Brutto`, `Cash_Flow`, статьи, поездки, `Multiple_Commission`, снимок фонда.

| Колонка / поле | Что означает |
|---|---|
| `salary` | доход водителя после аренды, партнёра и VAT_8 |
| `total` | итог после наличных, топлива, перепробега и 1% брутто |
| `gross_profit` | касса приложений, сумма трёх Gross_Profit_* |
| `cash` / `cashless` | наличные и безнал |
| `vat_8` | комиссия парка в процентах от Gross_Profit |
| `rental_price` | аренда уже за рабочие дни |
| `partner_services` | фиксированные услуги партнёра |
| `fuel` | топливо водителя за неделю, плюсом |
| `mileage_km` / `mileage` | пробег дробный и округлённый |
| `mileage_penalty` | штраф за перепробег, плюсом |
| `worked_days` | число рабочих дней по календарю |
| `actually_issued` | сумма статьи Ведомость за этот период |
| `payload` | полный набор полей расчёта |
| `components` | промежуточные суммы и причины пропуска начислений |
| `sources` | сколько строк сводок нашлось |
| `vehicles` | машины водителя в периоде |

В Zoho модуль ведомости называется `Client_Reports`. Недельные сводки уходят в модуль `Trips`. Связь с CRM: `zoho_record_id` в локальной таблице.

---

## 13. SQL для сверки

Водитель и все внешние ID:

```sql
SELECT
    d.id,
    d.full_name,
    d.city,
    d.enable_reports,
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

Ведомость и сводки на ту же неделю. У Uber конец периода на день позже:

```sql
SELECT
    r.period_start_date,
    r.period_end_date,
    r.salary,
    r.total,
    r.gross_profit,
    r.cash,
    r.fuel,
    u.uber_net,
    u.uber_cash,
    b.bolt_net,
    b.bolt_cash,
    f.fn_net
FROM zoho_driver_profit_reports r
LEFT JOIN (
    SELECT driver_id, report_start_date, report_end_date,
           SUM(net_earnings) AS uber_net,
           SUM(cash_gross_earnings) AS uber_cash
    FROM zoho_uber_summaries
    WHERE report_type = 'Еженедельный'
    GROUP BY driver_id, report_start_date, report_end_date
) u ON u.driver_id = r.driver_id
   AND u.report_start_date = r.period_start_date
   AND u.report_end_date = DATE_ADD(r.period_end_date, INTERVAL 1 DAY)
LEFT JOIN (
    SELECT driver_id, report_start_date, report_end_date,
           SUM(net_earnings) AS bolt_net,
           SUM(collected_cash) AS bolt_cash
    FROM zoho_bolt_secret_summaries
    WHERE report_type = 'Еженедельный'
    GROUP BY driver_id, report_start_date, report_end_date
) b ON b.driver_id = r.driver_id
   AND b.report_start_date = r.period_start_date
   AND b.report_end_date = r.period_end_date
LEFT JOIN (
    SELECT driver_id, report_start_date, report_end_date,
           SUM(net_earnings) AS fn_net
    FROM zoho_freenow_summaries
    WHERE report_type = 'Еженедельный'
    GROUP BY driver_id, report_start_date, report_end_date
) f ON f.driver_id = r.driver_id
   AND f.report_start_date = r.period_start_date
   AND f.report_end_date = r.period_end_date
WHERE r.driver_id = 123
  AND r.period_start_date = '2026-06-01'
  AND r.period_end_date = '2026-06-07';
```

Проверка Salary, Total и контрольного равенства:

```sql
SELECT
    id,
    salary,
    total,
    gross_profit,
    cash,
    vat_8,
    rental_price,
    partner_services,
    fuel,
    mileage_penalty,
    CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.Commission_Brutto')), '0') AS DECIMAL(12,2)) AS commission_brutto,
    ROUND(salary - (gross_profit - rental_price - partner_services - vat_8), 2) AS diff_salary,
    ROUND(total - (gross_profit - cash - vat_8
        - CAST(COALESCE(JSON_UNQUOTE(JSON_EXTRACT(payload, '$.Commission_Brutto')), '0') AS DECIMAL(12,2))
        - rental_price - fuel - mileage_penalty - partner_services), 2) AS diff_total
FROM zoho_driver_profit_reports
WHERE driver_id = 123
  AND period_start_date = '2026-06-01'
  AND period_end_date = '2026-06-07';
```

Рабочие дни по календарю:

```sql
WITH RECURSIVE dates AS (
    SELECT DATE('2026-06-01') AS d
    UNION ALL
    SELECT DATE_ADD(d, INTERVAL 1 DAY) FROM dates WHERE d < '2026-06-07'
)
SELECT COUNT(DISTINCT dates.d) AS worked_days_calc
FROM dates
JOIN cell_statuses cs
  ON cs.client_id = 123
 AND cs.category = 'drivers'
 AND cs.start_date <= dates.d
 AND cs.end_date >= dates.d
JOIN statuses s ON s.id = cs.status_id AND s.category = 'drivers'
WHERE COALESCE(s.is_transition, 0) <> 1
  AND LOWER(TRIM(s.name)) IN ('о','o','0','работает','робота','працює','працюе','work','working');
```

Топливо по машине за месяц, без деления на водителей:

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
GROUP BY v.id, v.board_number, v.reg_number;
```

Проводки руху за неделю:

```sql
SELECT
    i.accrual_date,
    i.type,
    i.amount,
    c.name AS category,
    i.comment
FROM driver_financial_items i
LEFT JOIN driver_financial_item_categories c ON c.id = i.category_id
WHERE i.driver_id = 123
  AND i.accrual_date BETWEEN '2026-06-01' AND '2026-06-07'
ORDER BY i.accrual_date, i.id;
```

---

## 14. Где цифры обычно расходятся

| Что увидели | Куда смотреть |
|---|---|
| Uber не сходится с ведомостью | даты сводки: конец на день позже. Если городов несколько, строки сначала сложите |
| Gross_Profit_Uber не равен gross_earnings сводки | ведомость берёт наличные плюс paid_to_you |
| 1% есть, а в Salary его нет | Commission_Brutto уменьшает только Total |
| Аренда меньше недельной ставки | ставка делится на 7 и умножается на рабочие дни |
| Услуги партнёра 0 при рабочих днях | нет заработка или нет поездок, либо галка выключена |
| Топливо меньше суммы заправок машины | заправку поделили на нескольких водителей или водитель уже не владел машиной |
| Cash_Flow не равен сумме виджета | ДТП исключено, Ведомость этой недели тоже, плюсуется прошлая Ведомость |
| В Zoho топливо отрицательное | так и отправляется, в базе оно плюсовое |
| Ведомости нет | `enable_reports` выключен или нет связки `zoho_drivers` |
| Старая неделя посчиталась по сегодняшнему тарифу | смотрите `driver_work_variant_periods` |

Служебные таблицы `jobs`, `failed_jobs`, токены кабинета и пароли в выгрузки не кладём. Из `bolt_secret_accounts` достаточно имени, `company_id`, города и страны.

Описание собрано по текущему расчёту на декабрь 2026. Если цифра перестала сходиться, сначала откройте `payload` конкретной ведомости.
