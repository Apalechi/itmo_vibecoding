# API Documentation - Сервис бонусных баллов

## Базовый URL

```
http://localhost:8080
```

## Endpoints

### 1. Добавление бонусных баллов

Добавляет бонусные баллы пользователю с опциональным временем жизни.

**Endpoint:** `POST /v1/points/add`

**Request Body:**
```json
{
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "amount": 100,
  "ttl_days": 30
}
```

**Параметры:**
- `user_id` (string, required) - UUID пользователя
- `amount` (integer, required) - Количество баллов (должно быть > 0)
- `ttl_days` (integer, optional) - Время жизни баллов в днях (0 = без ограничения)

**Response:** `201 Created`
```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "amount": 100,
  "type": "deposit",
  "status": "completed",
  "expires_at": "2025-12-25T12:00:00Z",
  "created_at": "2025-11-25T12:00:00Z",
  "remaining_amount": 100
}
```

**Ошибки:**
- `400 Bad Request` - Невалидные параметры
- `500 Internal Server Error` - Ошибка сервера

---

### 2. Списание бонусных баллов

Списывает бонусные баллы у пользователя по принципу FIFO (сначала самые старые).

**Endpoint:** `POST /v1/points/withdraw`

**Request Body:**
```json
{
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "amount": 50
}
```

**Параметры:**
- `user_id` (string, required) - UUID пользователя
- `amount` (integer, required) - Количество баллов для списания (должно быть > 0)

**Response:** `200 OK`
```json
{
  "message": "points withdrawn successfully"
}
```

**Ошибки:**
- `400 Bad Request` - Невалидные параметры или недостаточно баллов
  ```json
  {
    "error": "insufficient funds"
  }
  ```
- `500 Internal Server Error` - Ошибка сервера

---

### 3. Получение баланса пользователя

Возвращает текущий баланс бонусных баллов пользователя.

**Endpoint:** `GET /v1/points/:id/balance`

**Параметры URL:**
- `id` (string, required) - UUID пользователя

**Response:** `200 OK`
```json
{
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "total_amount": 150
}
```

**Ошибки:**
- `404 Not Found` - Пользователь не найден
- `500 Internal Server Error` - Ошибка сервера

---

### 4. Получение информации о сгорающих баллах

Возвращает список баллов которые сгорят в указанное количество дней.

**Endpoint:** `GET /v1/points/:id/expiring?days=7`

**Параметры URL:**
- `id` (string, required) - UUID пользователя

**Query параметры:**
- `days` (integer, optional) - Количество дней (по умолчанию 7)

**Response:** `200 OK`
```json
{
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "days": 7,
  "expiring_points": [
    {
      "amount": 50,
      "expires_at": "2025-12-01T12:00:00Z"
    },
    {
      "amount": 30,
      "expires_at": "2025-12-02T12:00:00Z"
    }
  ]
}
```

**Ошибки:**
- `400 Bad Request` - Невалидный параметр days
- `404 Not Found` - Пользователь не найден
- `500 Internal Server Error` - Ошибка сервера

---

### 5. Резервирование баллов

Резервирует баллы для последующего списания. Используется для двухфазного списания.

**Endpoint:** `POST /v1/points/reserve`

**Request Body:**
```json
{
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "amount": 100
}
```

**Параметры:**
- `user_id` (string, required) - UUID пользователя
- `amount` (integer, required) - Количество баллов для резервирования

**Response:** `201 Created`
```json
{
  "reservation_id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "message": "points reserved successfully"
}
```

**Примечание:** Зарезервированные баллы не учитываются в доступном балансе до тех пор пока резервирование не будет подтверждено или отменено.

**Ошибки:**
- `400 Bad Request` - Невалидные параметры или недостаточно баллов
- `500 Internal Server Error` - Ошибка сервера

---

### 6. Подтверждение резервирования

Подтверждает резервирование и окончательно списывает баллы.

**Endpoint:** `POST /v1/points/commit`

**Request Body:**
```json
{
  "reservation_id": "b2c3d4e5-f6a7-8901-bcde-f12345678901"
}
```

**Параметры:**
- `reservation_id` (string, required) - UUID резервирования

**Response:** `200 OK`
```json
{
  "message": "reservation committed successfully"
}
```

**Ошибки:**
- `400 Bad Request` - Невалидный reservation_id
- `404 Not Found` - Резервирование не найдено или уже обработано
- `500 Internal Server Error` - Ошибка сервера

---

### 7. Отмена резервирования

Отменяет резервирование и возвращает баллы пользователю.

**Endpoint:** `POST /v1/points/rollback`

**Request Body:**
```json
{
  "reservation_id": "b2c3d4e5-f6a7-8901-bcde-f12345678901"
}
```

**Параметры:**
- `reservation_id` (string, required) - UUID резервирования

**Response:** `200 OK`
```json
{
  "message": "reservation rolled back successfully"
}
```

**Ошибки:**
- `400 Bad Request` - Невалидный reservation_id
- `404 Not Found` - Резервирование не найдено или уже обработано
- `500 Internal Server Error` - Ошибка сервера

---

## Устаревшие endpoints (для обратной совместимости)

### POST /v1/transactions

Старый endpoint для создания транзакций. Работает но не рекомендуется для использования.

### GET /v1/users/:id/balance

Старый endpoint для получения баланса. Работает но не рекомендуется для использования.

---

## Типовые сценарии использования

### Сценарий 1: Простое начисление и списание

```bash
# 1. Начислить баллы
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d '{"user_id": "USER_UUID", "amount": 100, "ttl_days": 30}'

# 2. Проверить баланс
curl http://localhost:8080/v1/points/USER_UUID/balance

# 3. Списать баллы
curl -X POST http://localhost:8080/v1/points/withdraw \
  -H "Content-Type: application/json" \
  -d '{"user_id": "USER_UUID", "amount": 50}'
```

### Сценарий 2: Двухфазное списание (с резервированием)

```bash
# 1. Зарезервировать баллы
RESERVATION=$(curl -s -X POST http://localhost:8080/v1/points/reserve \
  -H "Content-Type: application/json" \
  -d '{"user_id": "USER_UUID", "amount": 100}')

RESERVATION_ID=$(echo $RESERVATION | jq -r '.reservation_id')

# 2. Выполнить бизнес-логику (например, оплату)
# ...

# 3a. Если успешно - подтвердить
curl -X POST http://localhost:8080/v1/points/commit \
  -H "Content-Type: application/json" \
  -d "{\"reservation_id\": \"$RESERVATION_ID\"}"

# 3b. Если ошибка - отменить
curl -X POST http://localhost:8080/v1/points/rollback \
  -H "Content-Type: application/json" \
  -d "{\"reservation_id\": \"$RESERVATION_ID\"}"
```

### Сценарий 3: Проверка сгорающих баллов

```bash
# Проверить баллы которые сгорят в ближайшие 7 дней
curl "http://localhost:8080/v1/points/USER_UUID/expiring?days=7"

# Проверить баллы которые сгорят в ближайшие 30 дней
curl "http://localhost:8080/v1/points/USER_UUID/expiring?days=30"
```

---

## Коды ошибок

| Код | Описание |
|-----|----------|
| 200 | Успешный запрос |
| 201 | Ресурс успешно создан |
| 400 | Невалидные параметры запроса |
| 404 | Ресурс не найден |
| 405 | Метод не разрешен |
| 500 | Внутренняя ошибка сервера |

---

## Формат ошибок

Все ошибки возвращаются в формате:

```json
{
  "error": "описание ошибки"
}
```

или

```json
{
  "error": {
    "field_name": "описание ошибки поля"
  }
}
```

---

## Особенности реализации

### FIFO списание

Баллы списываются в порядке их начисления (First In First Out). Сначала списываются самые старые баллы.

### Консистентность

Используются транзакции БД и блокировки (FOR UPDATE) для обеспечения консистентности при параллельных запросах.

### TTL баллов

Баллы с истекшим сроком жизни автоматически не учитываются при:
- Получении баланса
- Списании
- Резервировании

### Резервирование

Механизм резервирования решает проблему когда:
1. Сервис списывает баллы
2. Но аварийно завершается до завершения операции
3. Резервирование позволяет откатить списание если операция не завершилась

Поток работы:
1. `reserve` - баллы резервируются (уменьшается доступный баланс)
2. Выполнение бизнес-логики
3. `commit` - окончательное списание ИЛИ `rollback` - возврат баллов
