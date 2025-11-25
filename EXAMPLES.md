# Примеры использования сервиса бонусных баллов

## Содержание

1. [Базовые операции](#базовые-операции)
2. [Работа с TTL](#работа-с-ttl)
3. [Резервирование баллов](#резервирование-баллов)
4. [Сложные сценарии](#сложные-сценарии)
5. [Обработка ошибок](#обработка-ошибок)

---

## Базовые операции

### Пример 1: Начисление баллов новому пользователю

```bash
# Генерируем UUID для нового пользователя
USER_ID=$(uuidgen)

# Начисляем 100 баллов без ограничения срока действия
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{
    \"user_id\": \"$USER_ID\",
    \"amount\": 100,
    \"ttl_days\": 0
  }"
```

**Результат:**
```json
{
  "id": "a1b2c3d4-...",
  "user_id": "YOUR-UUID-HERE",
  "amount": 100,
  "type": "deposit",
  "status": "completed",
  "created_at": "2025-11-25T12:00:00Z",
  "remaining_amount": 100
}
```

### Пример 2: Проверка баланса

```bash
curl http://localhost:8080/v1/points/$USER_ID/balance
```

**Результат:**
```json
{
  "user_id": "YOUR-UUID-HERE",
  "total_amount": 100
}
```

### Пример 3: Списание баллов

```bash
curl -X POST http://localhost:8080/v1/points/withdraw \
  -H "Content-Type: application/json" \
  -d "{
    \"user_id\": \"$USER_ID\",
    \"amount\": 30
  }"
```

**Результат:**
```json
{
  "message": "points withdrawn successfully"
}
```

---

## Работа с TTL

### Пример 4: Начисление баллов с разными сроками действия

```bash
USER_ID="653F535D-10BA-4186-A05B-74493354F13B"

# Начисляем 50 баллов со сроком действия 7 дней
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{
    \"user_id\": \"$USER_ID\",
    \"amount\": 50,
    \"ttl_days\": 7
  }"

# Начисляем 100 баллов со сроком действия 30 дней
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{
    \"user_id\": \"$USER_ID\",
    \"amount\": 100,
    \"ttl_days\": 30
  }"

# Начисляем 200 баллов без ограничения срока
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{
    \"user_id\": \"$USER_ID\",
    \"amount\": 200,
    \"ttl_days\": 0
  }"
```

### Пример 5: Проверка сгорающих баллов

```bash
# Проверяем баллы которые сгорят в ближайшие 7 дней
curl "http://localhost:8080/v1/points/$USER_ID/expiring?days=7"

# Проверяем баллы которые сгорят в ближайшие 30 дней
curl "http://localhost:8080/v1/points/$USER_ID/expiring?days=30"

# Проверяем баллы которые сгорят в ближайший год
curl "http://localhost:8080/v1/points/$USER_ID/expiring?days=365"
```

**Результат (для 7 дней):**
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

**Результат (для 30 дней):**
```json
{
  "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
  "days": 30,
  "expiring_points": [
    {
      "amount": 50,
      "expires_at": "2025-12-02T12:00:00Z"
    },
    {
      "amount": 100,
      "expires_at": "2025-12-25T12:00:00Z"
    }
  ]
}
```

---

## Резервирование баллов

### Пример 6: Успешная покупка с резервированием

```bash
USER_ID="653F535D-10BA-4186-A05B-74493354F13B"

# 1. Резервируем 100 баллов
RESPONSE=$(curl -s -X POST http://localhost:8080/v1/points/reserve \
  -H "Content-Type: application/json" \
  -d "{
    \"user_id\": \"$USER_ID\",
    \"amount\": 100
  }")

echo "Reservation response: $RESPONSE"

# Извлекаем reservation_id
RESERVATION_ID=$(echo $RESPONSE | jq -r '.reservation_id')
echo "Reservation ID: $RESERVATION_ID"

# 2. Проверяем что баланс уменьшился
curl http://localhost:8080/v1/points/$USER_ID/balance

# 3. Выполняем бизнес-логику (например, оплата заказа)
# ... ваша логика здесь ...

# 4. Если успешно - подтверждаем
curl -X POST http://localhost:8080/v1/points/commit \
  -H "Content-Type: application/json" \
  -d "{
    \"reservation_id\": \"$RESERVATION_ID\"
  }"

# 5. Проверяем финальный баланс
curl http://localhost:8080/v1/points/$USER_ID/balance
```

### Пример 7: Отмена покупки с откатом резервирования

```bash
USER_ID="653F535D-10BA-4186-A05B-74493354F13B"

# 1. Резервируем баллы
RESPONSE=$(curl -s -X POST http://localhost:8080/v1/points/reserve \
  -H "Content-Type: application/json" \
  -d "{
    \"user_id\": \"$USER_ID\",
    \"amount\": 50
  }")

RESERVATION_ID=$(echo $RESPONSE | jq -r '.reservation_id')
echo "Reserved with ID: $RESERVATION_ID"

# 2. Выполняем бизнес-логику
# ... возникла ошибка оплаты ...

# 3. Откатываем резервирование
curl -X POST http://localhost:8080/v1/points/rollback \
  -H "Content-Type: application/json" \
  -d "{
    \"reservation_id\": \"$RESERVATION_ID\"
  }"

# 4. Баллы вернулись на счет
curl http://localhost:8080/v1/points/$USER_ID/balance
```

---

## Сложные сценарии

### Пример 8: FIFO списание

```bash
USER_ID=$(uuidgen)

# Добавляем баллы в разное время
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 50, \"ttl_days\": 0}"

echo "Waiting 2 seconds..."
sleep 2

curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 100, \"ttl_days\": 0}"

echo "Waiting 2 seconds..."
sleep 2

curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 150, \"ttl_days\": 0}"

# Проверяем баланс (должен быть 300)
echo "Total balance:"
curl http://localhost:8080/v1/points/$USER_ID/balance

# Списываем 125 баллов
# Должно списаться: 50 из первого + 75 из второго
curl -X POST http://localhost:8080/v1/points/withdraw \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 125}"

# Остаток должен быть 175
echo "Balance after withdrawal:"
curl http://localhost:8080/v1/points/$USER_ID/balance
```

### Пример 9: Программа лояльности

```bash
#!/bin/bash
# Симуляция программы лояльности

USER_ID="653F535D-10BA-4186-A05B-74493354F13B"

echo "=== День 1: Покупка на 5000 руб ==="
# Начисляем 5% (250 баллов) со сроком 90 дней
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 250, \"ttl_days\": 90}"

echo -e "\n=== День 15: Покупка на 3000 руб ==="
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 150, \"ttl_days\": 90}"

echo -e "\n=== День 30: Использование баллов ==="
# Клиент хочет использовать 200 баллов
curl -X POST http://localhost:8080/v1/points/withdraw \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 200}"

echo -e "\n=== Проверка баланса ==="
curl http://localhost:8080/v1/points/$USER_ID/balance

echo -e "\n=== Проверка сгорающих баллов ==="
curl "http://localhost:8080/v1/points/$USER_ID/expiring?days=90"
```

### Пример 10: Корзина с применением баллов

```bash
#!/bin/bash
# Симуляция покупки с использованием бонусных баллов

USER_ID="653F535D-10BA-4186-A05B-74493354F13B"
CART_TOTAL=5000  # Сумма корзины
POINTS_TO_USE=500  # Хотим использовать 500 баллов

echo "=== Корзина: $CART_TOTAL руб, используем $POINTS_TO_USE баллов ==="

# 1. Проверяем доступные баллы
BALANCE=$(curl -s http://localhost:8080/v1/points/$USER_ID/balance | jq -r '.total_amount')
echo "Доступно баллов: $BALANCE"

if [ "$BALANCE" -lt "$POINTS_TO_USE" ]; then
  echo "Недостаточно баллов!"
  exit 1
fi

# 2. Резервируем баллы
RESPONSE=$(curl -s -X POST http://localhost:8080/v1/points/reserve \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": $POINTS_TO_USE}")

RESERVATION_ID=$(echo $RESPONSE | jq -r '.reservation_id')
echo "Баллы зарезервированы: $RESERVATION_ID"

# 3. Пытаемся провести оплату
echo "Обработка платежа..."
sleep 2

# Симуляция успешной оплаты (в реальности здесь был бы вызов платежного шлюза)
PAYMENT_SUCCESS=true

# 4. Подтверждаем или откатываем
if [ "$PAYMENT_SUCCESS" = true ]; then
  echo "Оплата успешна, подтверждаем списание баллов"
  curl -s -X POST http://localhost:8080/v1/points/commit \
    -H "Content-Type: application/json" \
    -d "{\"reservation_id\": \"$RESERVATION_ID\"}"

  echo -e "\nНачисляем новые баллы за покупку (5%)"
  NEW_POINTS=$((CART_TOTAL / 100 * 5))
  curl -s -X POST http://localhost:8080/v1/points/add \
    -H "Content-Type: application/json" \
    -d "{\"user_id\": \"$USER_ID\", \"amount\": $NEW_POINTS, \"ttl_days\": 90}"
else
  echo "Ошибка оплаты, откатываем резервирование"
  curl -s -X POST http://localhost:8080/v1/points/rollback \
    -H "Content-Type: application/json" \
    -d "{\"reservation_id\": \"$RESERVATION_ID\"}"
fi

echo -e "\n=== Финальный баланс ==="
curl http://localhost:8080/v1/points/$USER_ID/balance
```

---

## Обработка ошибок

### Пример 11: Недостаточно баллов

```bash
USER_ID=$(uuidgen)

# Начисляем 50 баллов
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 50, \"ttl_days\": 0}"

# Пытаемся списать 100 баллов
curl -X POST http://localhost:8080/v1/points/withdraw \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 100}"
```

**Результат:** HTTP 400
```json
{
  "error": "insufficient funds"
}
```

### Пример 12: Невалидный UUID

```bash
curl http://localhost:8080/v1/points/invalid-uuid/balance
```

**Результат:** HTTP 404
```json
{
  "error": "the requested resource could not be found"
}
```

### Пример 13: Невалидные параметры

```bash
# Отрицательное количество баллов
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$(uuidgen)\", \"amount\": -50, \"ttl_days\": 0}"

# Отрицательный TTL
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$(uuidgen)\", \"amount\": 50, \"ttl_days\": -10}"
```

**Результат:** HTTP 400
```json
{
  "error": {
    "amount": "must be positive"
  }
}
```

### Пример 14: Двойное подтверждение резервирования

```bash
USER_ID="653F535D-10BA-4186-A05B-74493354F13B"

# Резервируем баллы
RESPONSE=$(curl -s -X POST http://localhost:8080/v1/points/reserve \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 50}")

RESERVATION_ID=$(echo $RESPONSE | jq -r '.reservation_id')

# Подтверждаем первый раз
curl -X POST http://localhost:8080/v1/points/commit \
  -H "Content-Type: application/json" \
  -d "{\"reservation_id\": \"$RESERVATION_ID\"}"

# Пытаемся подтвердить второй раз
curl -X POST http://localhost:8080/v1/points/commit \
  -H "Content-Type: application/json" \
  -d "{\"reservation_id\": \"$RESERVATION_ID\"}"
```

**Результат второго запроса:** HTTP 404
```json
{
  "error": "the requested resource could not be found"
}
```

---

## Полезные скрипты

### Сброс пользователя для тестирования

```bash
#!/bin/bash
# reset_user.sh - Удаляет все транзакции пользователя

USER_ID=$1

if [ -z "$USER_ID" ]; then
  echo "Usage: ./reset_user.sh USER_UUID"
  exit 1
fi

psql -U itmo_ledger -d itmo_ledger << EOF
DELETE FROM transactions WHERE user_id = '$USER_ID';
EOF

echo "User $USER_ID reset successfully"
```

### Просмотр истории транзакций

```bash
#!/bin/bash
# view_transactions.sh - Показывает все транзакции пользователя

USER_ID=$1

if [ -z "$USER_ID" ]; then
  echo "Usage: ./view_transactions.sh USER_UUID"
  exit 1
fi

psql -U itmo_ledger -d itmo_ledger << EOF
SELECT
  id,
  type,
  amount,
  remaining_amount,
  status,
  expires_at,
  created_at
FROM transactions
WHERE user_id = '$USER_ID'
ORDER BY created_at DESC;
EOF
```

### Массовое начисление баллов

```bash
#!/bin/bash
# bulk_add_points.sh - Начисляет баллы списку пользователей

AMOUNT=$1
TTL_DAYS=$2

if [ -z "$AMOUNT" ] || [ -z "$TTL_DAYS" ]; then
  echo "Usage: ./bulk_add_points.sh AMOUNT TTL_DAYS"
  exit 1
fi

# Читаем список пользователей из файла users.txt
while IFS= read -r user_id; do
  echo "Adding $AMOUNT points to $user_id"
  curl -s -X POST http://localhost:8080/v1/points/add \
    -H "Content-Type: application/json" \
    -d "{\"user_id\": \"$user_id\", \"amount\": $AMOUNT, \"ttl_days\": $TTL_DAYS}" \
    > /dev/null
  echo "Done"
done < users.txt

echo "Bulk operation completed"
```
