# Octo AI Work — посібник користувача та оператора

> Від нового рядка в Google Sheets до результату в Slack і `Results`.
>
> **Актуальність:** перевірено 28 липня 2026 року  
> **Для кого:** тестери, менеджери, оператори та адміністратори першої лінії

Цей посібник пояснює щоденну роботу із системою без занурення в API, SQL або
внутрішній код. Для звичайного запуску не потрібно знати UUID Octo-профілів,
API-токени, callback URL або структуру job.

> [!IMPORTANT]
> Система призначена лише для погоджених і фактично перевірених кейсів.
> Категорія, тип порушення, evidence та `approvedBy` задаються адміністратором
> у захищеній конфігурації workflow. Не додавайте неперевірені або вигадані
> дані.

> [!CAUTION]
> На момент перевірки live intake усе ще містить `approvedBy=TEST_ONLY` та
> тестове evidence з `example.invalid`. Водночас поточний adapter реально
> натискає Submit. До заміни цих значень на перевірені production-дані
> workflow слід вважати **лише тестовим** і не використовувати для реальних
> кейсів. Canonical template генерує campaign prefix `CMP-`, тоді як live test
> workflow на дату перевірки використовує тимчасовий prefix `0CMP-`; перед
> production їх потрібно узгодити.

> [!NOTE]
> `PREPARED` — історична назва успішного статусу. У поточному browser adapter
> вона означає, що система натиснула **Submit**, побачила очікуване
> підтвердження, безпечно зупинила Octo-профіль і записала результат.

## Зміст

- [Що робить система](#що-робить-система)
- [Швидкий старт](#швидкий-старт)
- [Як заповнити Targets](#як-заповнити-targets)
- [Шлях одного запуску](#шлях-одного-запуску)
- [Jobs, slots, профілі та concurrency](#jobs-slots-профілі-та-concurrency)
- [Cooldown](#cooldown)
- [Статуси](#статуси)
- [Google Sheets Results](#google-sheets-results)
- [Slack-повідомлення](#slack-повідомлення)
- [Повторні запуски та дедуплікація](#повторні-запуски-та-дедуплікація)
- [Якщо результату немає](#якщо-результату-немає)
- [Часті питання](#часті-питання)
- [Короткий технічний runbook](#короткий-технічний-runbook)
- [Словник](#словник)

---

## Що робить система

Оператор додає Android package ID і потрібну кількість запусків у Google
Sheets. Далі система:

1. знаходить новий рядок;
2. перевіряє формат даних;
3. створює окремий job для кожного slot;
4. ставить jobs у PostgreSQL-чергу;
5. видає кожному активному job окремий доступний Octo-профіль;
6. відкриває профіль через Octo Local API;
7. проходить browser flow, заповнює форму та надсилає її;
8. перевіряє підтвердження;
9. записує успіх у `Results`;
10. надсилає фінальний результат у Slack.

```mermaid
flowchart LR
    U["Користувач / тестер"] --> T["Google Sheets<br/>Targets"]
    T --> I["n8n<br/>Bundle intake"]
    I --> API["Worker API"]
    API --> DB[("PostgreSQL<br/>Jobs · Events · Profiles")]
    DB --> P["Worker<br/>2 processor loops"]
    P --> O["Octo Local API<br/>Exclusive profile lease"]
    O --> B["Octo Browser + Playwright<br/>Form flow"]
    B --> P
    P --> DB
    DB --> C["Callback dispatcher"]
    C --> N["n8n<br/>Status callback"]
    N --> R["Google Sheets<br/>Results"]
    N --> TS["Technical Slack"]
    N --> MS["Managers Slack<br/>Final statuses only"]

    classDef user fill:#e8f0fe,stroke:#4285f4,color:#172b4d;
    classDef automation fill:#fff4e5,stroke:#f59e0b,color:#4a2b00;
    classDef storage fill:#e8f5e9,stroke:#34a853,color:#17351f;
    classDef output fill:#f3e8ff,stroke:#8b5cf6,color:#321a4d;

    class U,T user;
    class I,API,P,O,B,C,N automation;
    class DB storage;
    class R,TS,MS output;
```

---

## Швидкий старт

1. Відкрийте аркуш **Targets**.
2. Додайте **новий рядок унизу таблиці**.
3. У `bundle_id` вставте Android package ID.
4. У `profile_count` вкажіть кількість потрібних slots.
5. Не змінюйте headers і не додавайте зайвих колонок.
6. Зачекайте приблизно одну хвилину, поки n8n побачить новий рядок.
7. Стежте за фінальним повідомленням у менеджерському Slack.
8. Для успішних slots перевірте нові рядки в аркуші **Results**.

Приклад:

| bundle_id | profile_count |
|---|---:|
| `com.example.application` | `3` |

Цей рядок означає: створити одну кампанію і три окремі jobs — slots `1`, `2`
та `3`.

> [!WARNING]
> Trigger реагує на **додавання нового рядка**. Редагування старого рядка не є
> новим запуском.

### Поточні runtime-параметри

| Параметр | Поточне значення |
|---|---:|
| Перевірка нових рядків n8n | приблизно раз на хвилину |
| Перевірка worker queue | раз на 2 секунди |
| Worker concurrency | `2` |
| Фактичний static profile pool | `1` профіль |
| Максимум browser-спроб | `3` |
| Максимум callback-спроб | `8` |
| Cooldown profile/package | `1 день + 15–60 хв` |
| Manager Slack | лише фінальні SUCCESS / FAIL / CAPTCHA |

Значення в цій таблиці описують live-конфігурацію на дату, зазначену на
початку документа.

---

## Як заповнити Targets

В аркуші мають бути рівно два headers:

```text
bundle_id | profile_count
```

| Поле | Що вводити | Приклад |
|---|---|---|
| `bundle_id` | Android package ID, не URL | `com.company.product` |
| `profile_count` | Ціле число від `1` до `100` | `2` |

### Правила

- `bundle_id` має виглядати як Android package ID із крапками;
- `profile_count` — це кількість jobs, а не кількість одночасних браузерів;
- адміністратор може встановити для окремого bundle ліміт нижче `100`;
- у Targets не потрібно додавати Google Play URL, Octo UUID, ім’я, locale,
  proxy, callback URL або токени;
- policy category/type/subtype, discovery fields, evidence та approver
  налаштовуються централізовано;
- не копіюйте у таблицю credentials або інші секрети.

### Звідки беруться ім’я та Location

Після видачі профілю worker читає locale із закінчення його назви. Наприклад:

- `... UK` → locale `en_GB`, Location `United Kingdom`;
- `... IT` → locale `it_IT`, Location `Italy`.

Ім’я генерується стабільно для конкретного Octo-профілю. Поле
`discoveryLocation` не визначається з locale — воно належить до централізованої
policy-конфігурації.

---

## Шлях одного запуску

```mermaid
flowchart TD
    A["Новий рядок у Targets"] --> B{"bundle_id і profile_count<br/>валідні?"}
    B -->|Ні| X["Job не створюється<br/>n8n execution error"]
    B -->|Так| C["Створити daily campaign"]
    C --> D["Розгорнути profile_count<br/>у slots 1..N"]
    D --> E["Окремий idempotent job<br/>для кожного slot"]
    E --> F["QUEUED"]
    F --> G{"Є придатний<br/>вільний профіль?"}
    G -->|Ні| H["Залишитися в черзі<br/>lease · cooldown · quarantine"]
    H --> G
    G -->|Так| I["Exclusive profile lease"]
    I --> J["Octo + browser flow"]
    J --> K{"Результат"}
    K -->|Підтверджений успіх| L["PREPARED"]
    L --> M["Results + Slack SUCCESS"]
    K -->|Тимчасова помилка| R["RETRY_SCHEDULED"]
    R --> G
    K -->|CAPTCHA| Q["CAPTCHA_REQUIRED<br/>Slack CAPTCHA"]
    K -->|Auth / page / інша помилка| Z["Terminal error<br/>Slack FAIL"]

    classDef ok fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef wait fill:#fef3c7,stroke:#d97706,color:#78350f;
    classDef fail fill:#fee2e2,stroke:#dc2626,color:#7f1d1d;

    class L,M ok;
    class F,H,R wait;
    class X,Q,Z fail;
```

### Що відбувається всередині browser flow

1. Octo запускає leased-профіль.
2. Worker підключається до локального browser endpoint.
3. Перед формою відкриваються дві контрольні сторінки по 5 секунд.
4. Worker відкриває погоджену Google-форму.
5. Перевіряє URL, heading, поля та login redirect. CAPTCHA класифікується,
   якщо після Submit не з’явилося підтвердження і CAPTCHA стала видимою.
6. Заповнює ім’я, package, policy та discovery-поля.
7. Між діями є короткі контрольовані паузи, тому flow не завершується миттєво.
8. Worker знаходить рівно одну кнопку Submit, натискає її та очікує
   підтвердження.
9. Octo-профіль зупиняється.
10. Job і callback записуються в PostgreSQL.

---

## Jobs, slots, профілі та concurrency

### Що таке slot

Один рядок Targets створює одну кампанію. Значення `profile_count=N` створює
slots від `1` до `N`, а кожен slot стає окремим job.

Наприклад:

```text
profile_count = 4
→ slot 1
→ slot 2
→ slot 3
→ slot 4
```

### Як працює concurrency

Поточна конфігурація worker: `concurrency=2`.

- є два незалежні processor loops;
- одночасно можуть виконуватися максимум два jobs;
- кожному одночасному job потрібен окремий вільний профіль;
- один профіль не може бути leased двома jobs;
- `profile_count=50` створить 50 jobs, але не відкриє 50 браузерів одночасно;
- jobs уже в черзі продовжують оброблятися незалежно від нових рядків.

Фактичний паралелізм:

```text
мінімум(concurrency, кількість вільних придатних профілів)
```

> [!NOTE]
> На момент останньої перевірки сервер має `concurrency=2`, але static allowlist
> містить один профіль. Тому фактичний паралелізм зараз дорівнює `1`. Після
> додавання другого придатного профілю worker зможе виконувати два jobs
> одночасно.

### Lease, sticky retry та quarantine

- **Lease** гарантує, що один профіль належить лише одному job.
- **Sticky retry** повторює тимчасово невдалий job на тому самому профілі.
- **Quarantine** блокує профіль, якщо worker не може довести, що browser
  безпечно зупинений.
- Профіль повертається з quarantine лише після ручної перевірки та явного
  підтвердження оператора.

---

## Cooldown

Після успішного `PREPARED` для конкретної пари `profile + package` вмикається:

```text
1 день + випадкові 15–60 хвилин
```

Отже, фактичний cooldown триває від `24:15` до `25:00`.

- випадкова кількість хвилин генерується один раз;
- точна дата зберігається в PostgreSQL як `cooldown_until`;
- кожен poll читає ту саму дату, а не генерує новий delay;
- cooldown діє лише для того самого package;
- після звільнення lease профіль може бути доступним для іншого package;
- cooldown записується лише після підтвердженого успіху.

> [!NOTE]
> Нове правило не змінює старі append-only history rows заднім числом.
> `1 день + 15–60 хв` застосовується до нових успішних `PREPARED` після
> розгортання цієї версії.

### Важливий приклад

Якщо доступний один профіль, а для одного bundle задано `profile_count=3`:

1. перший slot може завершитися зараз;
2. другий чекатиме завершення cooldown;
3. після другого успіху почнеться новий cooldown;
4. третій slot чекатиме ще раз.

Тому велике `profile_count` саме по собі не пришвидшує обробку. Для швидшої
роботи потрібні кілька придатних профілів, а concurrency усе одно обмежена
двома jobs.

```mermaid
flowchart LR
    subgraph JOB["Job lifecycle"]
        direction LR
        JQ["QUEUED"] --> JP["PREPARING"]
        JP -->|Success| JS["PREPARED"]
        JP -->|Transient error| JR["RETRY_SCHEDULED"]
        JR -->|Backoff завершився| JP
        JP -->|Login| JA["AUTH_REQUIRED"]
        JP -->|CAPTCHA| JC["CAPTCHA_REQUIRED"]
        JP -->|Form changed| JG["PAGE_CHANGED"]
        JP -->|Permanent error| JF["FAILED"]
    end

    subgraph PROFILE["Octo profile lifecycle"]
        direction LR
        PA["Available"] --> PL["Exclusive lease"]
        PL -->|Success + confirmed stop| PC["Cooldown for same package<br/>24h + 15–60m"]
        PC -->|cooldown_until минув| PA
        PL -->|Retry + confirmed stop| PB["Backoff<br/>Sticky UUID"]
        PB --> PL
        PL -->|Unknown browser state| PQ["Quarantine"]
        PQ -->|Manual stop check<br/>and clear| PA
    end

    JP -. "використовує" .-> PL
    JS -. "записує cooldown" .-> PC
    JR -. "той самий UUID" .-> PB
```

---

## Статуси

| Статус | Що означає | Manager Slack | Дія оператора |
|---|---|---|---|
| `QUEUED` | Job очікує worker або профіль | Ні | Зачекати; якщо довго — перевірити пул і cooldown |
| `PREPARING` | Профіль leased, browser flow виконується | Ні | Зазвичай нічого |
| `RETRY_SCHEDULED` | Тимчасова помилка; буде автоматичний retry | Ні | Не створювати ручний дубль |
| `PREPARED` | Submit підтверджений, cleanup завершений | `✅ SUCCESS` | Перевірити рядок у Results |
| `AUTH_REQUIRED` | Профіль потребує авторизації | `❌ FAIL` | Авторизувати та перевірити профіль |
| `CAPTCHA_REQUIRED` | Виявлено CAPTCHA | `🧩 CAPTCHA` | Не обходити; перейти до погодженого ручного процесу |
| `PAGE_CHANGED` | Структура форми змінилася | `❌ FAIL` | Передати адміністратору для перевірки selectors |
| `FAILED` | Термінальна помилка | `❌ FAIL` | Читати code/message та технічні логи |

### Retry

- максимальна кількість browser-спроб: `3`;
- перша затримка після transient error: `30 секунд`;
- наступна затримка збільшується експоненційно;
- `AUTH_REQUIRED`, `CAPTCHA_REQUIRED` і `PAGE_CHANGED` не обходяться
  автоматичним retry;
- manager channel не отримує проміжний `RETRY_SCHEDULED`.

---

## Google Sheets Results

У `Results` записуються тільки успішні jobs зі статусом `PREPARED`.

| Поле | Що означає |
|---|---|
| `delivery_id` | Ідентифікатор callback delivery |
| `job_id` | Унікальний UUID job |
| `case_id` | Ідентифікатор конкретного case/slot |
| `campaign_id` | Daily campaign для bundle; наприклад `CMP-20260728-a1b2c3d4` |
| `profile_slot` | Номер slot |
| `profile_count` | Загальна кількість slots |
| `generated_name` | Ім’я, прив’язане до Octo-профілю |
| `profile_uuid` | Фактично використаний профіль |
| `package_id` | Оброблений Android package |
| `status` | Для нормального result — `PREPARED` |
| `success` | Для нормального result — `true` |
| `attempt_count` | Скільки browser-спроб було виконано |
| `error_code` | Для успіху порожнє |
| `error_message` | Для успіху порожнє |
| `updated_at` | Час завершення |

Помилки не додаються як нормальні рядки в `Results`. Вони залишаються в
authoritative PostgreSQL history та надсилаються у Slack.

> [!WARNING]
> Callback webhook працює в режимі `onReceived`: worker вважає delivery
> прийнятим, щойно n8n отримав HTTP-запит, ще до завершення Slack/Google Sheets
> nodes. Тому статус callback `DELIVERED` не гарантує, що повідомлення або рядок
> уже записані. Якщо output відсутній, перевіряйте n8n execution; PostgreSQL
> залишається authoritative history.

> [!TIP]
> Якщо callback рідко буде доставлений повторно через неоднозначну network
> відповідь, однакові `delivery_id` і `job_id` допоможуть розпізнати дубль.

---

## Slack-повідомлення

Є два різні типи Slack-повідомлень.

### Manager Slack

Manager channel отримує лише фінальні результати:

- `PREPARED` → `✅ SUCCESS`;
- `FAILED`, `AUTH_REQUIRED`, `PAGE_CHANGED` → `❌ FAIL`;
- `CAPTCHA_REQUIRED` → `🧩 CAPTCHA`.

`QUEUED`, `PREPARING` і `RETRY_SCHEDULED` менеджерам не надсилаються.

Приклад:

```text
✅ Статус: SUCCESS
Дата завершення: 28.07.2026, 14:42:18 (Europe/Berlin)
Початок: 28.07.2026, 14:41:05 (Europe/Berlin)
Тривалість: 73.2 с
Кампанія / bundle: CMP-20260728-a1b2c3d4
Package / bundle ID: com.example.application
Профіль: Reporting Profile 41 UK (profile-uuid)
Слот: 2 / 3
Job ID: job-uuid
```

`Тривалість` показує час останньої browser-спроби. Час очікування в `QUEUED`
і попередні retry до цього числа не входять.

Для помилки додається:

```text
Помилка: BROWSER_TIMEOUT — Browser preparation timed out
```

Для CAPTCHA:

```text
🧩 Статус: CAPTCHA
CAPTCHA: за місяць 4, усього 11 (2026-07, Europe/Berlin)
```

### Technical Slack

Technical channel отримує:

- детальні success/error callback-и;
- transient та attention statuses;
- profile title та UUID;
- error code/message і технічний контекст.

Окремий workflow для n8n errors існує та активний, але live intake/callback
workflow зараз не мають підтвердженого `errorWorkflow` binding. Тому не
покладайтеся лише на автоматичний Slack alert про падіння node — перевіряйте
список executions у n8n.

```mermaid
flowchart TD
    A["Worker callback"] --> B["Validate and map status"]

    B --> C{"Technical route"}
    C -->|PREPARED + success=true| D["Technical SUCCESS Slack"]
    D --> E["Append row to Results"]
    C -->|Будь-який інший status| F["Technical error / attention Slack"]

    B --> G{"Manager notification?"}
    G -->|QUEUED / PREPARING / RETRY_SCHEDULED| H["Без manager message"]
    G -->|PREPARED| I["✅ SUCCESS"]
    G -->|FAILED / AUTH_REQUIRED / PAGE_CHANGED| J["❌ FAIL"]
    G -->|CAPTCHA_REQUIRED| K["🧩 CAPTCHA + counters"]

    I --> M["Human-readable fields:<br/>start · finish · duration<br/>bundle · package · profile<br/>slot · Job ID"]
    J --> M
    K --> M
```

---

## Повторні запуски та дедуплікація

n8n створює deterministic daily campaign у timezone `Europe/Berlin`.
Idempotency key включає campaign, slot і версію flow.

Це означає:

- точний повтор того самого bundle/slot у той самий день не створює новий job;
- повторний рядок не перезапускає вже завершений job;
- зміна `profile_count` для того самого bundle в той самий день може створити
  idempotency conflict, тому не використовуйте це як спосіб продовжити запуск;
- наступного календарного дня створюється новий daily campaign;
- контрольований повтор у той самий день має робити адміністратор через нову
  погоджену версію campaign/flow key.

> [!WARNING]
> Не дублюйте рядки багато разів, якщо результат не з’явився одразу. Спочатку
> перевірте job, профілі, cooldown і n8n execution.

---

## Якщо результату немає

```mermaid
flowchart TD
    A["Немає очікуваного результату"] --> B{"Минуло менше<br/>2 хвилин?"}
    B -->|Так| C["Зачекати наступний poll n8n"]
    B -->|Ні| D{"Є execution<br/>в intake workflow?"}

    D -->|Ні| E["Перевірити:<br/>workflow Active<br/>Google OAuth<br/>новий рядок<br/>точні headers"]
    D -->|Так| F{"Де зупинилося?"}

    F -->|Build slots| G["Перевірити bundle_id,<br/>profile_count, protected limit<br/>та SETTINGS"]
    F -->|Create job| H["Перевірити worker health,<br/>Header Auth та idempotency"]
    F -->|Job QUEUED| I["Перевірити usable profiles,<br/>lease, cooldown, quarantine<br/>і pause flag"]
    F -->|RETRY_SCHEDULED| J["Не дублювати job<br/>Дочекатися auto retry"]
    F -->|PREPARED без Results| K["Перевірити callback workflow,<br/>Google credential, Sheet ID<br/>та headers Results"]
    F -->|Немає manager Slack| L["Перевірити terminal status,<br/>Slack credential/channel<br/>і node Notify managers"]

    classDef action fill:#e8f0fe,stroke:#4285f4,color:#172b4d;
    classDef warn fill:#fff4e5,stroke:#f59e0b,color:#4a2b00;
    class C,E,G,H,I,J,K,L action;
    class A,B,D,F warn;
```

### Типові випадки

| Симптом | Найімовірніша причина | Що робити |
|---|---|---|
| Нового n8n execution немає | Відредаговано старий рядок або trigger/OAuth не працює | Додати новий рядок; перевірити workflow та credential |
| `Build controlled campaign slots` упав | Невірний package/count або protected settings | Перевірити input та звернутися до адміністратора |
| `Create profile preparation job` повернув `400` | Payload/config не пройшов validation | Відкрити node error і прочитати точне поле |
| `401` від Octo Local API | Octo client не авторизований | Авторизувати Octo та перевірити Local API |
| `BROWSER_TIMEOUT` | Сторінка/мережа/профіль не відповіли вчасно | Дочекатися automatic retry; потім читати technical error |
| SOCKS/proxy details у `BROWSER_ERROR` або `BROWSER_TIMEOUT` | Проблема proxy конкретного профілю | Перевірити profile/proxy; не дублювати job |
| Довго `QUEUED` | Немає вільного usable profile або діє cooldown | Перевірити pool, lease, cooldown, quarantine |
| `CAPTCHA_REQUIRED` | Форма показала CAPTCHA | Не обходити; перейти до ручного погодженого процесу |
| `PAGE_CHANGED` | Form contract або selector змінився | Передати адміністратору; не робити масовий rerun |
| SUCCESS у Slack, але немає Results | Callback workflow або Google Sheets append упав | Перевірити n8n execution та Google credential |

---

## Часті питання

### Чи потрібно вказувати UUID профілю?

Ні. У звичайному режимі worker сам вибирає профіль із дозволеного pool. UUID
задає адміністратор лише для контрольованого static-allowlist тесту.

### Чому `profile_count=50`, а одночасно працює лише один або два браузери?

`profile_count` — розмір черги. Concurrency зараз дорівнює `2`, а фактична
кількість одночасних jobs також обмежена кількістю вільних профілів.

### Чи може один профіль працювати з тим самим bundle повторно?

Так, але лише після його `cooldown_until`. Зараз це `1 день + 15–60 хв`.

### Чи може той самий профіль працювати з іншим bundle?

Так, якщо lease вже звільнений, профіль enabled, не quarantined і немає іншого
активного обмеження.

### Новий рядок продовжує попередній запуск?

Ні. Уже створена черга працює самостійно. Новий рядок створює нову
campaign/slots лише тоді, коли його idempotency keys ще не існують.

### Чому manager Slack нічого не показує під час retry?

Це очікувано. Manager channel отримує лише фінальний SUCCESS, FAIL або CAPTCHA.
Проміжний retry видно в technical channel та PostgreSQL history.

### Чи може Slack-повідомлення прийти двічі?

Рідкісний повтор можливий через at-least-once callback delivery. Однаковий
`Job ID` означає той самий job, а не новий запуск.

### Де зберігається `approvedBy`?

Воно входить у захищений job payload і зберігається в PostgreSQL разом з
authoritative job/audit history. Це не user input із Targets і не обов’язкове
поле менеджерського Slack-повідомлення.

### Чи потрібні окремі Google Sheets URL для Targets і Results?

Не обов’язково. Це можуть бути дві tabs одного spreadsheet. Для n8n все одно
окремо налаштовуються spreadsheet ID та sheet/tab ID кожної операції.

### Що буде, якщо Slack або Google Sheets тимчасово недоступні?

Authoritative job status і events залишаються в PostgreSQL. Помилка n8n
залишається у списку executions. Автоматичний Slack alert про помилку n8n
можливий лише після явного binding error workflow. Оператор перевіряє
execution і відновлює credential/service, не створюючи browser job повторно
навмання.

---

## Короткий технічний runbook

Цей розділ призначений для оператора з доступом до VPS.

### Перевірити сервіси

```bash
cd /root/apps/app/octo_ai_work
docker compose ps
```

Очікування: `postgres`, `n8n` і `worker` мають статус `healthy`.

### Перевірити worker

```bash
docker compose logs --no-color --tail=100 worker
```

У startup logs мають бути:

```text
worker_started ... concurrency=2
processor_started ... :1
processor_started ... :2
callback_dispatcher_started
```

### Перевірити n8n

```bash
docker compose logs --no-color --tail=100 n8n
```

Шукайте activation трьох workflows:

- Google Sheets bundle intake;
- result to Google Sheets or Slack;
- n8n errors to Slack.

### Перевірити Octo Local API

```bash
ss -lntp | grep ':58888'
```

Очікування: процес Octo Browser слухає порт `58888`. Worker звертається до
нього через loopback URL `http://127.0.0.1:58888`.

> [!WARNING]
> Поточний процес спостерігався на `0.0.0.0:58888`, а не лише на loopback.
> Переконайтеся, що firewall блокує зовнішній доступ до `58888`; за можливості
> обмежте listener до loopback.

### Після reboot

На момент перевірки `octo-client.service` і `octo-profile-sync.timer/service`
не були встановлені або активні, а Octo був запущений вручну. Після reboot
обов’язково перевірте процес і порт `58888` перед додаванням нових рядків.
Автоматичне відновлення Octo/Cloud sync зараз не слід вважати гарантованим.

### Не робіть без перевірки

- не видаляйте job, щоб “спробувати ще раз”;
- не очищайте quarantine, поки не підтверджено, що профіль зупинений;
- не змінюйте callback URL або idempotency version у live workflow без
  погодженого rollout;
- не імпортуйте workflow без повторного publish та restart n8n;
- не вставляйте credentials у Sheets, Slack або git.

---

## Де розміщена логіка

| Призначення | Workflow / node |
|---|---|
| Читання нового bundle | `google-sheets-bundle-intake-prepare-only.json` |
| Побудова campaign і slots | `Build controlled campaign slots` |
| Створення worker job | `Create profile preparation job` |
| Callback і Results | `status-callback-to-google-sheets.json` |
| Manager status filter | `Should notify managers?` |
| Manager Slack sender | `Notify managers` |
| Technical success | `Send success to Slack` |
| Technical error | `Send error to Slack` |
| Помилки самого n8n | `workflow-errors-to-slack.json` — потребує binding у settings кожного workflow |

Manager sender фізично міститься у workflow
`status-callback-to-google-sheets.json`.

---

## Словник

| Термін | Просте пояснення |
|---|---|
| **Bundle / package** | Android package ID застосунку |
| **Campaign** | Група slots для одного bundle у конкретний день |
| **Slot** | Один запланований запуск усередині campaign |
| **Job** | Окрема одиниця роботи в PostgreSQL-черзі |
| **Profile pool** | Дозволений набір Octo-профілів |
| **Lease** | Тимчасове ексклюзивне закріплення профілю за job |
| **Concurrency** | Максимальна кількість jobs, які worker обробляє паралельно |
| **Cooldown** | Заборона повторно використовувати profile для того самого package до `cooldown_until` |
| **Sticky retry** | Повторна спроба на тому самому профілі |
| **Quarantine** | Блокування профілю з невизначеним browser state |
| **Idempotency** | Захист від випадкового дублювання того самого job |
| **Callback** | Повідомлення worker → n8n про зміну статусу |
| **Authoritative history** | Повна історія jobs/events у PostgreSQL |

---

## Як GitHub показує діаграми

Діаграми в цьому файлі записані як fenced-блоки:

````text
```mermaid
flowchart LR
    A --> B
```
````

GitHub рендерить їх безпосередньо на сторінці `README.md`. У редакторі без
підтримки Mermaid буде видно вихідний текст діаграми — сама документація при
цьому залишається читабельною.

Google Docs не виконує Mermaid-код. Для копії в Google Drive діаграми потрібно
попередньо експортувати в PNG/SVG і вставити як картинки. Канонічною
версіонованою першоджерельною документацією рекомендується залишити цей
`README.md` у Git.
