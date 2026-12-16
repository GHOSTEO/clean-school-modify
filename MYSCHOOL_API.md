# Документация API «Госуслуги Моя Школа» (Форк / Альтернативный клиент)

Техническое руководство по протоколу мобильного клиента **«Госуслуги Моя Школа»** (ФГИС «Моя Школа» / ЕПГУ): авторизация через ЕСИА (OAuth2 + PKCE), вечное продление сессии, получение расписания, домашних заданий, оценок, итогов, статистики класса и скачивание прикреплённых файлов.

> Документация составлена по фактическому рабочему протоколу, проверенному на реальных аккаунтах родителей и учеников. Исходный код приложения сюда не входит — описан только сетевой слой и модели данных, достаточные для создания собственного форка/клиента на Android, iOS, Web (через прокси) или Desktop.

---

## Содержание

1. [Базовые хосты, заголовки и TLS](#1-базовые-хосты-заголовки-и-tls)
2. [Авторизация через ЕСИА (OAuth2 + PKCE `fat_code`)](#2-авторизация-через-есиа-oauth2--pkce-fat_code)
3. [Авторизация запросов и продление сессии](#3-авторизация-запросов-и-продление-сессии)
4. [Получение учеников и активация профиля](#4-получение-учеников-и-активация-профиля)
5. [Единая витрина данных (`POST /api/myschool/v1/datamart`)](#5-единая-витрина-данных-post-apimyschoolv1datamart)
6. [Схемы объектов: расписание, ДЗ, оценки, итоги, учителя](#6-схемы-объектов-расписание-дз-оценки-итоги-учителя)
7. [Связывание данных и нормализация оценок](#7-связывание-данных-и-нормализация-оценок)
8. [Скачивание и просмотр файлов к ДЗ](#8-скачивание-и-просмотр-файлов-к-дз)
9. [Чек-лист типичных граблей](#9-чек-лист-типичных-граблей)

---

## 1. Базовые хосты, заголовки и TLS

### Базовые URL

| Назначение | Base URL |
|---|---|
| Авторизация ЕПГУ (подпись, сохранение/обновление сессии) | `https://www.gosuslugi.ru/` |
| Авторизация ЕСИА (логин и обмен токенов) | `https://esia.gosuslugi.ru/` |
| API «Моя Школа» (ученики, витрина данных) | `https://www.gosuslugi.ru/api/myschool/` |

### Обязательный `User-Agent`

На все API-запросы (кроме самого WebView) необходимо передавать заголовок мобильного клиента:

```http
User-Agent: mp_gosuslugi_android_school/5.3.0.486
```

### Сертификаты Минцифры (TLS)

Домены `gosuslugi.ru` и `esia.gosuslugi.ru` используют цепочку сертификатов **НУЦ Минцифры РФ**, которой нет в стандартном truststore большинства Android-устройств, Linux/Node.js и Python.

Необходимо добавить в клиентский TrustManager (в дополнение к системному):
- `Russian Trusted Root CA`
- `Russian Trusted Sub CA`
- `Russian Trusted Sub CA 2024`

На Android собирается композитный `X509TrustManager`, который проверяет сертификат сначала системным хранилищем, а при отказе — хранилищем сертификатов Минцифры.

---

## 2. Авторизация через ЕСИА (OAuth2 + PKCE `fat_code`)

Официальный мобильный клиент использует поток OAuth2 с `response_type=fat_code` и PKCE (`S256`), при этом `client_secret` динамически подписывается сервером ЕПГУ.

### Константы

```text
CLIENT_ID                  = "PGU"
ESIA_SCOPE                 = "http://esia.gosuslugi.ru/usr_inf?mode=w http://esia.gosuslugi.ru/usr_sec?mode=w"
REDIRECT_URI               = "gosuslugi-school://delegatedauth"
TOKEN_EXCHANGE_REDIRECT_URI= "https://www.gosuslugi.ru/tut-nichego-net"
TERMINAL_TYPE              = "Android"
```

Также клиент один раз генерирует и сохраняет два стабильных идентификатора устройства:
- `deviceId` — 16-символьный hex (`ANDROID_ID`) или UUID v4.
- `instanceId` (он же `entToken`) — **строго Base64 (без переносов строк) от JSON-объекта `EntToken`** (если передать обычный UUID вместо Base64-JSON, `/aas/oauth2/te` упадёт с `ESIA-007007`!):

```json
{
  "persistent": { "device_id": "<deviceId>" },
  "rnd_id": "<uuid-v4>",
  "app_name": "MP_SCHOOL",
  "phone_model": "Pixel 8",
  "os_type": "android",
  "os_version": "14"
}
```

---

### Шаг 1. Получить подпись (`client_secret`, `time`, `stateMarker`)

```http
POST https://www.gosuslugi.ru/auth-provider/mobile/sign
Content-Type: application/json
User-Agent: mp_gosuslugi_android_school/5.3.0.486

{
  "scope": "http://esia.gosuslugi.ru/usr_inf?mode=w http://esia.gosuslugi.ru/usr_sec?mode=w",
  "client_id": "PGU"
}
```

Ответ `200 OK`:
```json
{
  "secret": "<base64-подпись>",
  "time": "2026.12.15 21:00:00 +0300",
  "stateMarker": "<uuid-state>"
}
```

---

### Шаг 2. Сгенерировать PKCE и собрать URL авторизации

1. Сгенерировать `code_verifier` — случайная строка длиной **43 символа** из алфавита `A-Za-z0-9-._~`.
2. Вычислить `code_challenge = Base64UrlNoPadding(SHA256(ASCII(code_verifier)))`.
3. Закодировать `timestamp` особым образом: `+` → `%2B`, пробел → `+`.
4. Собрать URL для WebView:

```text
https://esia.gosuslugi.ru/aas/oauth2/fc
  ?client_id=PGU
  &client_secret=<url_encode(secret)>
  &redirect_uri=gosuslugi-school%3A%2F%2Fdelegatedauth
  &scope=http://esia.gosuslugi.ru/usr_inf?mode=w+http://esia.gosuslugi.ru/usr_sec?mode=w
  &response_type=fat_code
  &state=<url_encode(stateMarker)>
  &timestamp=<encodedTimestamp>
  &code_challenge=<code_challenge>
  &code_challenge_method=S256
  &instanceId=<url_encode(instanceId)>
```

---

### Шаг 3. Открыть URL во встроенном WebView и перехватить `fat_code`

Важные нюансы WebView:
- Включить `javaScriptEnabled = true`, `domStorageEnabled = true`.
- Вырезать маркер `; wv` из `User-Agent` WebView (`replace("; wv)", ")").replace("; wv;", ";")`), чтобы антибот/2FA ЕСИА не ломались.
- В `shouldOverrideUrlLoading` и `onPageStarted`:
  1. Если URL начинается с `gosuslugi-school://delegatedauth` — остановить загрузку (`stopLoading()`), извлечь query-параметры `fat_code` и `state`, проверить совпадение `state == stateMarker` (если не пустой) и обработать `error`/`error_description`.
  2. Если URL имеет нестандартную схему (не `http`/`https`/`about`/`data`/`blob`, например `intent://` или диплинк в приложение подтверждения входа) — пробросить через `Intent.ACTION_VIEW` / `Intent.parseUri`, чтобы работало подтверждение входа через внешние приложения (Госуслуги / МАХ / Ключ).
- Изолированный WebView позволяет работать рядом с установленным официальным приложением «Госуслуги Моя Школа» без конфликта deep-link схемы `gosuslugi-school://`.

---

### Шаг 4. Обменять `fat_code` на токены ЕСИА

> **Критически важно:** при обмене токена в поле `redirect_uri` передаётся **`https://www.gosuslugi.ru/tut-nichego-net`**, а НЕ `gosuslugi-school://delegatedauth`!

```http
POST https://esia.gosuslugi.ru/aas/oauth2/te
Content-Type: application/x-www-form-urlencoded
User-Agent: mp_gosuslugi_android_school/5.3.0.486

client_id=PGU
&client_secret=<secret из шага 1>
&scope=http://esia.gosuslugi.ru/usr_inf?mode=w http://esia.gosuslugi.ru/usr_sec?mode=w
&state=<state из callback или шага 1>
&timestamp=<time из шага 1>
&instanceId=<instanceId>
&redirect_uri=https://www.gosuslugi.ru/tut-nichego-net
&fat_code=<fat_code из WebView>
&grant_type=fat_code
&token_type=Bearer
&terminal_name=<название устройства, напр. Build.DEVICE>
&terminal_type=Android
&code_verifier=<code_verifier из шага 2>
```

Ответ `200 OK`:
```json
{
  "access_token": "<JWT-токен ЕСИА>",
  "refresh_token": "<refresh-токен ЕСИА>",
  "expires_in": 3600,
  "oid": "1000123456"
}
```

---

### Шаг 5. Зарегистрировать мобильную сессию в ЕПГУ

```http
POST https://www.gosuslugi.ru/auth-provider/mobile/saveToken
Content-Type: application/json
User-Agent: mp_gosuslugi_android_school/5.3.0.486

{
  "id": "<deviceId>",
  "userId": "<oid из шага 4>",
  "name": "<terminal_name>",
  "expires": 3600,
  "accessToken": "<access_token из шага 4>",
  "type": "Android",
  "refreshToken": "<refresh_token из шага 4>",
  "entToken": "<instanceId>"
}
```

Ответ `200 OK`:
```json
{
  "sessionId": "<sp_session>",
  "accessToken": "<acc_t>"
}
```

Сохраняем в защищённое хранилище (Android Keystore / Encrypted prefs):
- `userId` = `oid`
- `sessionId` = `sessionResp.sessionId`
- `accessToken` = `sessionResp.accessToken`
- `refreshToken` = `tokens.refresh_token`
- `deviceId`, `instanceId`, `terminalName`

---

## 3. Авторизация запросов и продление сессии

### Как передаётся авторизация в `/api/myschool/*`

API «Моей Школы» аутентифицирует запросы **через Cookie**, а не через заголовок `Authorization: Bearer`.

На каждый запрос к `*.gosuslugi.ru` CookieJar обязан подставлять три куки из актуальной сессии:

```http
Cookie: u=<userId>; sp_session=<sessionId>; acc_t=<accessToken>
```

> **Важно:** при обработке `Set-Cookie` от сервера **игнорируйте** перезапись `u`, `sp_session`, `acc_t` в динамическом CookieJar — источником истины всегда должен быть `SessionManager`, иначе устаревший заголовок может затереть свежеобновлённый токен. Прочие технические куки балансировщика можно хранить в памяти по хосту.

### Двухуровневое продление сессии (без повторного логина)

Короткоживущая `sp_session` истекает быстрее, чем долгоживущий `acc_t`. Проактивно обновлять сессию стоит каждые **~45 минут** либо реактивно при получении `HTTP 401/403` (строго под `Mutex` / single-flight, чтобы параллельные запросы не гонялись друг с другом).

**Уровень 1 — быстрое пересоздание сессии по `acc_t`:**
```http
POST https://www.gosuslugi.ru/auth-provider/mobile/v2/createSession
Content-Type: application/json
User-Agent: mp_gosuslugi_android_school/5.3.0.486

{
  "userId": "<userId>",
  "accessToken": "<текущий acc_t>",
  "entToken": "<instanceId>",
  "id": "<deviceId>",
  "name": "<terminalName>",
  "type": "Android"
}
```
Ответ `200 OK`: новые `{ "sessionId": "...", "accessToken": "..." }`.

**Уровень 2 (fallback) — обновление через `refresh_token` ЕСИА:**
Если `createSession` вернул `400..404` и есть `refreshToken`:
1. Запросить свежую подпись `POST /auth-provider/mobile/sign`.
2. Обменять refresh-токен в `POST https://esia.gosuslugi.ru/aas/oauth2/te` с `grant_type=refresh_token` и `refresh_token=<refreshToken>` (те же `client_id`, `client_secret`, `scope`, `state`, `timestamp`, `instanceId`, `redirect_uri=https://www.gosuslugi.ru/tut-nichego-net`, `token_type=Bearer`, `terminal_name`, `terminal_type`).
3. Вызвать `POST /auth-provider/mobile/saveToken` и обновить `sessionId`, `accessToken`, `refreshToken`.

**Правило живучести:** на `5xx` и сетевых таймаутах/оффлайне сессию **не сбрасывать**! Выбрасывать пользователя на экран логина только при явном отзыве (`400..404`) на обоих уровнях.

---

## 4. Получение учеников и активация профиля

### Список доступных учеников

Сначала запрашивается роль родителя; если список пуст — пробуется роль ученика (аккаунт самого школьника):

```http
GET https://www.gosuslugi.ru/api/myschool/v2/auth/student?role=PARENT
Cookie: u=<userId>; sp_session=<sessionId>; acc_t=<accessToken>
User-Agent: mp_gosuslugi_android_school/5.3.0.486
```

Если вернулся пустой массив `[]`, повторяем с `?role=STUDENT`.

Ответ `200 OK`:
```json
[
  {
    "student_id": "12345678-aaaa-bbbb-cccc-1234567890ab",
    "student_first_name": "Иван",
    "student_last_name": "Иванов",
    "student_middle_name": "Иванович",
    "student_birth_date": "2010-05-14",
    "permission_mark": true,
    "trusted": true,
    "disabled": false,
    "student_region": "77",
    "student_region_active": true,
    "student_college_region": null,
    "student_college_region_active": false
  }
]
```

Отфильтровываем записи с `disabled == true` или пустым `student_id`.

### Подтверждение участия (`prn`)

Если у выбранного ученика `permission_mark` равно `null` или `false`, необходимо один раз подтвердить согласие, иначе витрина данных может не отдавать оценки/журнал:

```http
POST https://www.gosuslugi.ru/api/myschool/v1/auth/prn
Content-Type: application/json
Cookie: u=<userId>; sp_session=<sessionId>; acc_t=<accessToken>

{
  "student_id": "<student_id>",
  "prn_mark": true
}
```

---

## 5. Единая витрина данных (`POST /api/myschool/v1/datamart`)

Все данные дневника (уроки, ДЗ, файлы, оценки, итоги, четверти, учителя, события) отдаются через **один батчевый RPC-эндпоинт**:

```http
POST https://www.gosuslugi.ru/api/myschool/v1/datamart
Content-Type: application/json
Cookie: u=<userId>; sp_session=<sessionId>; acc_t=<accessToken>
User-Agent: mp_gosuslugi_android_school/5.3.0.486
```

### Тело запроса (массив объектов)

```json
[
  {
    "obj_type": "student_lessons",
    "student_id": "<student_id>",
    "interval_id": "502026",
    "hash": null
  },
  {
    "obj_type": "student_homeworks_materials",
    "student_id": "<student_id>",
    "interval_id": "502026",
    "hash": "<предыдущий hash из кэша или null>"
  },
  {
    "obj_type": "student_marks",
    "student_id": "<student_id>",
    "interval_id": "502026",
    "hash": null
  },
  {
    "obj_type": "student_classes",
    "student_id": "<student_id>",
    "interval_id": "2026",
    "hash": null
  }
]
```

### Формат `interval_id`

| Тип данных | Формат `interval_id` | Пример |
|---|---|---|
| Недельные (`student_lessons`, `student_homeworks_materials`, `student_marks`, `student_events`) | `WWYYYY` — номер недели года (2 цифры, с ведущим нулём, неделя начинается в понедельник, локаль `ru-RU`) + год этой недели (4 цифры) | `052026`, `502026` |
| Годовые (`student_classes`, `school_teaching_staff`, `student_pmarks`, `student_ymarks`) | Год начала учебного года (4 цифры). Если месяц ≥ 9 → `year`, иначе `year - 1`. Надёжнее запрашивать `[primaryYear, currentCalendarYear]` без дубликатов | `2025`, `2026` |

### Асинхронный поллинг `HTTP 202 Accepted`

> **Главная особенность витрины:** если данных в горячем кэше ЕПГУ ещё нет, сервер возвращает **`HTTP 202 Accepted`** с **пустым телом** и в фоне забирает их из регионального дневника.

Нельзя пытаться парсить JSON на `202`! Правильный цикл поллинга:
1. При `202` закрыть тело ответа, взять паузу из заголовка `Retry-After` (если 1..15 сек) либо по backoff-расписанию `400 → 600 → 900 → 1350 → 2000 мс`.
2. Повторять тот же самый POST-запрос до `200 OK` (общий таймаут ожидания ~30 секунд).
3. При `401`/`403` — выполнить обновление сессии (§3) и повторить один раз.

### Формат ответа `200 OK`

```json
[
  {
    "obj_type": "student_lessons",
    "student_id": "<student_id>",
    "interval_id": "502026",
    "hash": "a1b2c3d4...",
    "prev_hash": null,
    "data_status": "snapshot",
    "data": [
      {
        "obj_id": "lesson_98765",
        "obj_hash": "f0e1d2...",
        "obj_action": null,
        "lesson_id": "98765",
        "subject_name": "Физика",
        "...": "..."
      }
    ]
  }
]
```

Обработка `data_status`:
- **`snapshot`** — полная замена всех объектов для `(student_id, obj_type, interval_id)` и сохранение нового `hash`.
- **`delta`** — инкрементальное обновление: элементы с `"obj_action": "delete"` удалить из локального кэша по `obj_id`, остальные — upsert; сохранить новый `hash`.
- **`actual`** — данные не изменились (совпал `hash`), `data` пуст, просто обновить время проверки.
- **`error`** — ошибка по конкретному интервалу/типу (остальные элементы батча при этом валидны).

---

## 6. Схемы объектов: расписание, ДЗ, оценки, итоги, учителя

Каждый элемент внутри `data[]` содержит служебные поля `obj_id`, `obj_hash`, `obj_action` (опционально `"delete"`) + поля конкретного `obj_type` на том же уровне JSON.

### 6.1. `student_lessons` — уроки и расписание (интервал: `WWYYYY`)

```json
{
  "lesson_id": "100200300",
  "theme": "Закон сохранения импульса",
  "subject_id": "subj_12",
  "subject_name": "Физика",
  "room": "305",
  "start_datetime": "2026-12-15T08:30:00+03:00",
  "end_datetime": "2026-12-15T09:15:00+03:00",
  "is_distant": false,
  "link": "https://sferum.ru/...",
  "firstname": "Елена",
  "lastname": "Петрова",
  "patronymic": "Сергеевна",
  "lesson_type": 2,
  "type_value": null,
  "active": true,
  "teacher_id": "t_42"
}
```

Коды `lesson_type`:
- `1` — Контрольная работа (КР)
- `2` — Самостоятельная работа (СР)
- `3` — Диктант
- `4` — Сочинение
- `5` — Изложение
- `6` — Лабораторная работа
- `7` — Практическая работа
- `8` — ВПР / диагностическая работа

> Записи с `"active": false` нужно отфильтровывать (отменённые уроки).

---

### 6.2. `student_homeworks_materials` — домашние задания и файлы (интервал: `WWYYYY`)

```json
{
  "homeworks_id": "hw_554433",
  "subject_name": "Физика",
  "subject_id": "subj_12",
  "description": "§ 24, упр. 22 (1, 2). Подготовить конспект.",
  "plan_ready_date": "2026-12-17",
  "issue_lesson_id": "100200300",
  "ready_lesson_id": "100200412",
  "create_datetime": "2026-12-15T10:05:00+03:00",
  "materials": [
    {
      "id": "mat_1",
      "name": "Задачи_импульс.pdf",
      "size": 248310,
      "link": "https://www.gosuslugi.ru/api/myschool/..."
    }
  ],
  "additional_content": [
    {
      "id": "ext_1",
      "material_name": "Видеоурок ЦОК",
      "active": true,
      "material_url": "https://..."
    }
  ]
}
```

- `materials[]` — прямые файлы, прикреплённые учителем (PDF, DOCX, фото и т. д.).
- `additional_content[]` — прикреплённые внешние материалы (учитывать только при `active == true`).

---

### 6.3. `student_marks` — оценки и статистика класса (интервал: `WWYYYY`)

```json
{
  "marks_id": "m_991122",
  "student_id": "<student_id>",
  "period_id": "p_2",
  "lesson_id": "100200300",
  "subject_id": "subj_12",
  "subject_name": "Физика",
  "mark_date": "2026-12-15",
  "work_kind": "Самостоятельная работа",
  "work_name": "Работа по теме «Импульс»",
  "mark_value1": "4",
  "mark_value2": "5",
  "weight": "2",
  "work_type_value": 2,
  "comment": "Исправлена на уроке",
  "create_datetime": "2026-12-15T11:20:00+03:00",
  "students_test": [
    {
      "student_id": "<student_id>",
      "mark_value1": "5",
      "mark_value2": null,
      "weight": "2"
    },
    {
      "student_id": "other_student",
      "mark_value1": "4",
      "mark_value2": null,
      "weight": "2"
    }
  ]
}
```

- `students_test[]` содержит обезличенное распределение оценок всего класса за ту же работу — по нему строится гистограмма «Статистика класса» (свою оценку легко подсветить по `student_id`).

---

### 6.4. `student_classes` — класс и учебные периоды (интервал: `YYYY`)

```json
{
  "class_id": "cls_9a",
  "academ_year": 2026,
  "class_num": 9,
  "class_letter": "А",
  "school_id": "sch_77",
  "diary_id": "d_1",
  "periods": [
    {
      "period_id": "p_1",
      "period_num": 1,
      "period_type_value": 1,
      "period_start_date": "2026-09-01",
      "period_end_date": "2026-10-25",
      "period_is_study": true
    }
  ]
}
```

Используется для определения текущего класса (`class_num`), списка четвертей/триместров (`period_is_study == true`) и границ дат, по которым запрашиваются все недели периода для расчёта среднего балла.

---

### 6.5. `student_pmarks` — четвертные / триместровые итоги (интервал: `YYYY`)

```json
{
  "class_id": "cls_9a",
  "academ_year": 2026,
  "periods": [
    {
      "period_id": "p_1",
      "period_num": 1,
      "period_type_value": 1,
      "period_start_date": "2026-09-01",
      "period_end_date": "2026-10-25",
      "subject_id": "subj_12",
      "subject_name": "Физика",
      "fact": "5",
      "recent_plan": "4.82",
      "class_num": 9
    }
  ]
}
```

---

### 6.6. `student_ymarks` — годовые и итоговые оценки (интервал: `YYYY`)

```json
{
  "class_id": "cls_9a",
  "subject_id": "subj_12",
  "academ_year": 2026,
  "subject_name": "Физика",
  "fact": "5",
  "recent_plan": "5",
  "final_fact": "5"
}
```

---

### 6.7. `student_events` — школьные события (интервал: `WWYYYY`)

```json
{
  "event_id": "ev_1",
  "name": "Контрольная по алгебре",
  "place": "Каб. 204",
  "start_datetime": "2026-12-18T09:25:00+03:00",
  "end_datetime": "2026-12-18T10:10:00+03:00",
  "description": "Повторить квадратные уравнения",
  "type_value": 4,
  "is_mandatory": true
}
```

События с `type_value == 4` означают контрольную работу.

---

### 6.8. `school_teaching_staff` — педагогический состав (интервал: `YYYY`)

```json
{
  "teaching_staff": [
    {
      "teacher_id": "t_42",
      "lastname": "Петрова",
      "firstname": "Елена",
      "patronymic": "Сергеевна",
      "code": "TEACHER",
      "name": "Учитель физики"
    }
  ]
}
```

---

## 7. Связывание данных и нормализация оценок

### Связывание ДЗ с уроком
1. Приоритетно по точному совпадению `homework.ready_lesson_id == lesson.lesson_id`.
2. Fallback (если `ready_lesson_id` пуст): по паре `(subject_id, parseDate(plan_ready_date) == lessonDate)`.

### Связывание оценок с уроком
1. Приоритетно по `mark.lesson_id == lesson.lesson_id`.
2. Fallback (если `lesson_id` пуст): по `(mark_date == lessonDate)` и совпадению `subject_id` или `subject_name` (без учёта регистра). Отмечайте уже привязанные оценки в `Set`, чтобы на сдвоенных уроках (например, 2 урока физкультуры подряд) одна оценка не продублировалась дважды.

### Дедупликация уроков
Региональные витрины иногда отдают две записи на один и тот же временной слот `(start_datetime, end_datetime, subject)`. Схлопывайте их, отдавая приоритет записи, у которой заполнены ДЗ, оценки, тема, кабинет или учитель.

### Нормализация значений оценок (`mark_value1` / `mark_value2`)

| Что приходит в API | Как интерпретировать | Вклад в средний балл |
|---|---|---|
| `1`..`5` | Обычная числовая оценка | `1.0`..`5.0` с учётом `weight` |
| `mark_value1="4"` и `mark_value2="5"` (или строка `"45"`, `"4/5"`, `"4-5"`) | Сдвоенная/исправленная оценка → отображать **`4/5`** | Среднее двух цифр: `(4 + 5) / 2 = 4.5` |
| `"true"`, `"зачёт"`, `"зач"` | Зачёт | Не влияет |
| `"false"`, `"незачёт"`, `"нз"` | Незачёт | Не влияет |
| `"Д"`, `"."`, `"•"`, `"долг"` (или пусто + «долг» в `work_kind`/`comment`) | **Долг** (отдельная служебная отметка) | Не влияет |
| `"Н"`, `"Б"`, `"У"`, `"П"`, `"О"`, `"осв"` | Пропуск / Болел / Опоздание | Не влияет |
| Число в `mark_value1` + статус (`"Д"`, `"."`, `"Н"`, `"О"`) в `mark_value2` | Эмитить **два бейджа**: основную оценку и дополнительную пометку | Считается только число из `mark_value1` |

> **Единообразие средних баллов:** канонизируйте предметы по `subject_name.trim().lowercase()`, потому что в разных периодах `subject_id` одного предмета может различаться. Тогда средние баллы на вкладке четверти и на вкладке «Итоговые» будут совпадать до сотых.

---

## 8. Скачивание и просмотр файлов к ДЗ

### Откуда брать ссылки
1. `homework.materials[].link` — файлы-вложения (скачиваемые напрямую).
2. `homework.additional_content[].material_url` (где `active == true`) — внешние учебные материалы.
3. Из текста `homework.description` и `lesson.link` можно дополнительно вытаскивать обычные HTTP(S)-ссылки, оставленные учителем (Сферум, Яндекс.Диск, Google Docs и т. д.).

### Скачивание файлов с авторизацией
Файлы с доменов `*.gosuslugi.ru` закрыты авторизацией. Скачивать их нужно **тем же авторизованным HTTP-клиентом** (с `EpguCookieJar` → куки `u`, `sp_session`, `acc_t`, заголовком `User-Agent` и сертификатами Минцифры):

```http
GET <material.link>
Cookie: u=<userId>; sp_session=<sessionId>; acc_t=<accessToken>
User-Agent: mp_gosuslugi_android_school/5.3.0.486
```

Имя файла и MIME-тип определяются в следующем порядке:
1. Заголовок ответа `Content-Disposition` (`filename*=UTF-8''...` или `filename="..."` с URL-декодированием).
2. Поле `material.name` из JSON.
3. Расширение из заголовка `Content-Type` (если имя пришло без расширения).

### Просмотр файлов в WebView
Перед открытием любого URL на `*.gosuslugi.ru` во встроенном WebView необходимо вручную пробросить куки в `android.webkit.CookieManager`:

```kotlin
val origin = "https://$host"
cookieMgr.setCookie(origin, "u=${session.userId}; path=/; Secure")
cookieMgr.setCookie(origin, "sp_session=${session.sessionId}; path=/; Secure")
cookieMgr.setCookie(origin, "acc_t=${session.accessToken}; path=/; Secure")
cookieMgr.flush()
```

---

## 9. Чек-лист типичных граблей

1. **Ошибка `redirect_uri` при обмене `fat_code`** — в URL авторизации (`aas/oauth2/fc`) используется `gosuslugi-school://delegatedauth`, а в POST-обмене (`aas/oauth2/te`) строго `https://www.gosuslugi.ru/tut-nichego-net`.
2. **Краш JSON-парсера на `v1/datamart`** — эндпоинт регулярно отвечает `HTTP 202 Accepted` с пустым телом. Всегда читайте `Response<ResponseBody>` и проверяйте `code() == 202` до десериализации.
3. **TLS-ошибка `CertPathValidatorException` / `UNABLE_TO_VERIFY_LEAF_SIGNATURE`** — не подгружены корневые сертификаты Минцифры.
4. **Пустой список учеников** — у аккаунта школьника `?role=PARENT` возвращает `[]`; обязательно делайте fallback на `?role=STUDENT`.
5. **Пустая витрина у нового аккаунта** — не вызван `POST /api/myschool/v1/auth/prn` при `permission_mark != true`.
6. **Сессия слетает через час** — не настроен автоматический `POST /auth-provider/mobile/v2/createSession` (и fallback через `refresh_token`) либо `Set-Cookie` перезатирает свежие куки `u`/`sp_session`/`acc_t`.
7. **Неправильный `interval_id` на границе года** — неделя должна считаться по `WeekFields.of(Locale("ru", "RU"))` с `weekBasedYear()` (а не просто `date.year`), иначе конец декабря / начало января попадут в неверный интервал.
8. **Веб-версия / PWA (CORS)** — браузер не даст напрямую выставлять чужие куки и читать ответы `gosuslugi.ru` из-за CORS; для веб-клиента нужен легковесный reverse-proxy на бэкенде с установленными сертификатами Минцифры.
