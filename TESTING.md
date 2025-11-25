# Руководство по тестированию

## Запуск автоматических тестов

### Подготовка тестовой базы данных

Перед запуском тестов создайте тестовую базу данных:

```bash
# Подключение к PostgreSQL
psql -U postgres

# Создание тестовой БД
CREATE DATABASE itmo_ledger_test;
ALTER DATABASE itmo_ledger_test OWNER TO itmo_ledger;
\q

# Применение миграций к тестовой БД
export DB_DSN_TEST="postgres://itmo_ledger:Secret123@localhost/itmo_ledger_test?sslmode=disable"
migrate -path=./migrations -database=$DB_DSN_TEST up
```

### Запуск тестов

```bash
# Запуск всех тестов
go test ./internal/data -v

# Запуск конкретного теста
go test ./internal/data -v -run TestAddPoints

# Запуск тестов с покрытием
go test ./internal/data -cover -v
```

### Описание тестов

1. **TestAddPoints** - Проверка добавления баллов с TTL и без
2. **TestWithdrawPoints** - Проверка списания баллов и обработки недостаточного баланса
3. **TestFIFOWithdrawal** - Проверка что списание происходит по принципу FIFO
4. **TestGetExpiringPoints** - Проверка получения информации о сгорающих баллах
5. **TestReserveAndCommit** - Проверка резервирования и подтверждения
6. **TestReserveAndRollback** - Проверка резервирования и отката
7. **TestConcurrentWithdrawals** - Проверка консистентности при параллельных списаниях

## Ручное тестирование API

### Тест 1: Добавление баллов без TTL

```bash
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
    "amount": 100,
    "ttl_days": 0
  }'
```

Ожидаемый результат:
```json
{
  "id": "...",
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "amount": 100,
  "type": "deposit",
  "status": "completed",
  "created_at": "2025-11-25T12:00:00Z",
  "remaining_amount": 100
}
```

### Тест 2: Добавление баллов с TTL

```bash
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
    "amount": 50,
    "ttl_days": 7
  }'
```

Ожидаемый результат: должно быть поле `expires_at`

### Тест 3: Проверка баланса

```bash
curl http://localhost:8080/v1/points/653F535D-10BA-4186-A05B-74493354F13B/balance
```

Ожидаемый результат:
```json
{
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "total_amount": 150
}
```

### Тест 4: Списание баллов

```bash
curl -X POST http://localhost:8080/v1/points/withdraw \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
    "amount": 30
  }'
```

Ожидаемый результат:
```json
{
  "message": "points withdrawn successfully"
}
```

### Тест 5: Проверка баланса после списания

```bash
curl http://localhost:8080/v1/points/653F535D-10BA-4186-A05B-74493354F13B/balance
```

Ожидаемый результат:
```json
{
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "total_amount": 120
}
```

### Тест 6: Попытка списать больше чем есть

```bash
curl -X POST http://localhost:8080/v1/points/withdraw \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
    "amount": 200
  }'
```

Ожидаемый результат: HTTP 400 Bad Request
```json
{
  "error": "insufficient funds"
}
```

### Тест 7: Проверка сгорающих баллов

```bash
# Сгорающие баллы в ближайшие 7 дней
curl "http://localhost:8080/v1/points/653F535D-10BA-4186-A05B-74493354F13B/expiring?days=7"

# Сгорающие баллы в ближайшие 30 дней
curl "http://localhost:8080/v1/points/653F535D-10BA-4186-A05B-74493354F13B/expiring?days=30"
```

Ожидаемый результат:
```json
{
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "days": 7,
  "expiring_points": [
    {
      "amount": 50,
      "expires_at": "2025-12-02T12:00:00Z"
    }
  ]
}
```

### Тест 8: Резервирование баллов

```bash
curl -X POST http://localhost:8080/v1/points/reserve \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
    "amount": 40
  }'
```

Ожидаемый результат:
```json
{
  "reservation_id": "...",
  "message": "points reserved successfully"
}
```

Сохраните `reservation_id` для следующих тестов.

### Тест 9: Проверка баланса после резервирования

```bash
curl http://localhost:8080/v1/points/653F535D-10BA-4186-A05B-74493354F13B/balance
```

Баланс должен уменьшиться на 40 (зарезервированные баллы не учитываются).

### Тест 10: Подтверждение резервирования

```bash
curl -X POST http://localhost:8080/v1/points/commit \
  -H "Content-Type: application/json" \
  -d '{
    "reservation_id": "ВСТАВЬТЕ_RESERVATION_ID"
  }'
```

Ожидаемый результат:
```json
{
  "message": "reservation committed successfully"
}
```

### Тест 11: Резервирование и откат

```bash
# Резервирование
RESERVATION_RESPONSE=$(curl -s -X POST http://localhost:8080/v1/points/reserve \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
    "amount": 20
  }')

echo $RESERVATION_RESPONSE

# Откат резервирования
curl -X POST http://localhost:8080/v1/points/rollback \
  -H "Content-Type: application/json" \
  -d '{
    "reservation_id": "ВСТАВЬТЕ_НОВЫЙ_RESERVATION_ID"
  }'
```

Ожидаемый результат:
```json
{
  "message": "reservation rolled back successfully"
}
```

Баланс должен вернуться к исходному значению.

## Тестирование консистентности при параллельных запросах

### Тест на race condition

Создайте файл `test_concurrent.sh`:

```bash
#!/bin/bash

USER_ID="653F535D-10BA-4186-A05B-74493354F13B"

# Добавляем 1000 баллов
curl -s -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 1000, \"ttl_days\": 0}"

# Запускаем 10 параллельных списаний по 100 баллов каждое
for i in {1..10}; do
  curl -s -X POST http://localhost:8080/v1/points/withdraw \
    -H "Content-Type: application/json" \
    -d "{\"user_id\": \"$USER_ID\", \"amount\": 100}" &
done

wait

# Проверяем баланс (должен быть 0)
curl http://localhost:8080/v1/points/$USER_ID/balance
```

Запуск:
```bash
chmod +x test_concurrent.sh
./test_concurrent.sh
```

Ожидаемый результат: баланс должен быть 0 (все 10 операций должны выполниться успешно).

## Нагрузочное тестирование (опционально)

Используйте `wrk` или `ab` для нагрузочного тестирования:

```bash
# Установка wrk (macOS)
brew install wrk

# Тест на добавление баллов
wrk -t4 -c100 -d30s -s post.lua http://localhost:8080/v1/points/add
```

Создайте файл `post.lua`:
```lua
wrk.method = "POST"
wrk.body   = '{"user_id": "653F535D-10BA-4186-A05B-74493354F13B", "amount": 10, "ttl_days": 0}'
wrk.headers["Content-Type"] = "application/json"
```

## Проверка результатов в базе данных

```bash
# Подключение к БД
psql -U itmo_ledger -d itmo_ledger

# Просмотр всех транзакций пользователя
SELECT * FROM transactions
WHERE user_id = '653F535D-10BA-4186-A05B-74493354F13B'
ORDER BY created_at;

# Подсчет общего баланса
SELECT SUM(remaining_amount)
FROM transactions
WHERE user_id = '653F535D-10BA-4186-A05B-74493354F13B'
  AND type = 'deposit'
  AND status = 'completed'
  AND (expires_at IS NULL OR expires_at > NOW());

# Просмотр зарезервированных баллов
SELECT * FROM transactions
WHERE user_id = '653F535D-10BA-4186-A05B-74493354F13B'
  AND status = 'reserved';

\q
```

## Ожидаемые результаты

После выполнения всех тестов:

1. ✅ Баллы добавляются с правильным TTL
2. ✅ Баллы списываются по принципу FIFO
3. ✅ Невозможно списать больше баллов чем есть
4. ✅ Сгорающие баллы корректно отображаются
5. ✅ Резервирование работает корректно
6. ✅ Откат резервирования возвращает баллы
7. ✅ Параллельные операции не приводят к inconsistency
8. ✅ Баланс всегда консистентен
