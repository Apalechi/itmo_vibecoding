# Список изменений

## Обзор

Сервис был полностью переработан для решения следующих проблем:

1. ❌ **Проблема:** Баллы живут вечно, нет сгорания
   ✅ **Решение:** Добавлена поддержка TTL (time-to-live) для каждого начисления

2. ❌ **Проблема:** Race condition при параллельных запросах (Last Write Wins)
   ✅ **Решение:** Использование транзакций БД и блокировок (FOR UPDATE)

3. ❌ **Проблема:** Баллы теряются при аварийном завершении операции
   ✅ **Решение:** Реализован механизм двухфазного списания (reserve/commit/rollback)

---

## Технические изменения

### 1. База данных

#### Новые таблицы

**transactions** - основная таблица для хранения всех операций с баллами

```sql
CREATE TABLE transactions (
    id uuid PRIMARY KEY,
    user_id uuid NOT NULL,
    amount int NOT NULL CHECK (amount > 0),
    type varchar(20) NOT NULL,
    status varchar(20) NOT NULL DEFAULT 'completed',
    expires_at timestamp,
    created_at timestamp NOT NULL DEFAULT NOW(),
    reservation_id uuid,
    remaining_amount int NOT NULL
);
```

**Ключевые поля:**
- `expires_at` - дата истечения срока действия баллов
- `remaining_amount` - сколько баллов из транзакции еще доступно
- `reservation_id` - ID резервирования для двухфазного списания
- `status` - статус: completed, reserved, cancelled

#### Индексы для производительности

```sql
CREATE INDEX idx_transactions_user_id ON transactions(user_id);
CREATE INDEX idx_transactions_expires_at ON transactions(expires_at);
CREATE INDEX idx_transactions_user_status ON transactions(user_id, status);
CREATE INDEX idx_transactions_reservation_id ON transactions(reservation_id);
```

### 2. Бизнес-логика

#### Новые модели данных

**Transaction** - представляет одну транзакцию (начисление/списание)
```go
type Transaction struct {
    Id              uuid.UUID
    UserId          uuid.UUID
    Amount          int
    Type            string        // deposit, withdrawal, reserve
    Status          string        // completed, reserved, cancelled
    ExpiresAt       *time.Time
    CreatedAt       time.Time
    ReservationId   *uuid.UUID
    RemainingAmount int
}
```

**UserBalance** - агрегированный баланс пользователя
```go
type UserBalance struct {
    UserId         uuid.UUID
    TotalAmount    int
    ExpiringPoints []ExpiringPoints
}
```

#### Ключевые методы

**AddPoints** - начисление баллов с TTL
```go
func (m TransactionModel) AddPoints(userId uuid.UUID, amount int, ttlDays int) (*Transaction, error)
```

**WithdrawPoints** - списание баллов с FIFO и блокировками
```go
func (m TransactionModel) WithdrawPoints(userId uuid.UUID, amount int) error
```

**ReservePoints** - резервирование баллов
```go
func (m TransactionModel) ReservePoints(userId uuid.UUID, amount int) (*uuid.UUID, error)
```

**CommitReservation** - подтверждение резервирования
```go
func (m TransactionModel) CommitReservation(reservationId uuid.UUID) error
```

**RollbackReservation** - отмена резервирования
```go
func (m TransactionModel) RollbackReservation(reservationId uuid.UUID) error
```

### 3. API Endpoints

#### Новые endpoints

| Endpoint | Метод | Описание |
|----------|-------|----------|
| `/v1/points/add` | POST | Добавить баллы с TTL |
| `/v1/points/withdraw` | POST | Списать баллы |
| `/v1/points/:id/balance` | GET | Получить баланс |
| `/v1/points/:id/expiring` | GET | Получить сгорающие баллы |
| `/v1/points/reserve` | POST | Зарезервировать баллы |
| `/v1/points/commit` | POST | Подтвердить резервирование |
| `/v1/points/rollback` | POST | Отменить резервирование |

#### Сохранены старые endpoints

Для обратной совместимости сохранены:
- `POST /v1/transactions`
- `GET /v1/users/:id/balance`

### 4. Алгоритм FIFO списания

При списании баллов используется принцип "First In First Out":

1. Получаем все активные deposit транзакции пользователя с блокировкой
2. Сортируем по дате создания (ASC)
3. Списываем начиная с самых старых
4. Обновляем `remaining_amount` у каждой транзакции

```sql
SELECT id, remaining_amount, created_at
FROM transactions
WHERE user_id = $1
  AND type = 'deposit'
  AND status = 'completed'
  AND remaining_amount > 0
  AND (expires_at IS NULL OR expires_at > NOW())
ORDER BY created_at ASC
FOR UPDATE  -- Блокировка для консистентности
```

### 5. Механизм резервирования

**Поток работы:**

1. **Reserve** - создаются записи типа "reserve" со статусом "reserved"
   - Уменьшается `remaining_amount` у исходных deposit транзакций
   - Баллы становятся недоступными для других операций

2. **Business Logic** - выполняется бизнес-операция (оплата и т.д.)

3. **Commit** - резервирование превращается в окончательное списание
   - Статус меняется на "completed"
   - Тип меняется на "withdrawal"

4. **Rollback** - резервирование отменяется
   - Статус меняется на "cancelled"
   - `remaining_amount` возвращается обратно в deposit транзакции

### 6. Обработка истекших баллов

Баллы с истекшим TTL автоматически исключаются из расчетов:

```sql
WHERE expires_at IS NULL OR expires_at > NOW()
```

Нет необходимости в отдельном процессе очистки - баллы просто игнорируются.

---

## Файловая структура

### Новые файлы

```
cmd/api/
  points.go                    # Новые handlers для работы с баллами

internal/data/
  balances.go                  # Старая модель Balance (для обратной совместимости)
  transactions.go              # Новая модель Transaction
  transactions_test.go         # Тесты

migrations/
  000002_create_transactions_table.up.sql
  000002_create_transactions_table.down.sql

API.md                         # Документация API
SETUP.md                       # Инструкция по установке
TESTING.md                     # Руководство по тестированию
EXAMPLES.md                    # Примеры использования
CHANGES.md                     # Этот файл
```

### Измененные файлы

```
README.md                      # Обновлена документация
cmd/api/routes.go              # Добавлены новые маршруты
internal/data/models.go        # Добавлен TransactionModel
```

---

## Тесты

Добавлены следующие тесты:

1. **TestAddPoints** - начисление с TTL и без
2. **TestWithdrawPoints** - списание и проверка недостаточного баланса
3. **TestFIFOWithdrawal** - проверка FIFO алгоритма
4. **TestGetExpiringPoints** - получение сгорающих баллов
5. **TestReserveAndCommit** - резервирование и подтверждение
6. **TestReserveAndRollback** - резервирование и откат
7. **TestConcurrentWithdrawals** - проверка консистентности при параллельных операциях

### Запуск тестов

```bash
go test ./internal/data -v
```

---

## Миграция данных

### Для новых пользователей

Просто применить миграции:
```bash
migrate -path=./migrations -database=$DB_DSN up
```

### Для существующих данных

Если у вас есть данные в старой таблице `balances`, нужно их мигрировать:

```sql
-- Миграция существующих балансов в новую таблицу
INSERT INTO transactions (id, user_id, amount, type, status, remaining_amount)
SELECT
    gen_random_uuid(),
    id,
    amount,
    'deposit',
    'completed',
    amount
FROM balances
WHERE amount > 0;
```

---

## Производительность

### Оптимизации

1. **Индексы** на часто используемых полях (user_id, expires_at, status)
2. **FOR UPDATE** только для необходимых строк
3. **Пакетные операции** в одной транзакции
4. **COALESCE** для эффективного подсчета баланса

### Рекомендации

- Для высоконагруженных систем рассмотрите connection pooling
- Используйте prepared statements
- Мониторьте длинные транзакции
- Регулярно анализируйте query plans: `EXPLAIN ANALYZE`

---

## Обратная совместимость

Старые endpoints сохранены:
- `POST /v1/transactions` - работает, но использует старую модель
- `GET /v1/users/:id/balance` - работает, но использует старую модель

Рекомендуется переходить на новые endpoints для использования всех возможностей.

---

## Безопасность

1. **SQL Injection** - защита через prepared statements
2. **Race Conditions** - защита через FOR UPDATE
3. **Валидация входных данных** - проверка всех параметров
4. **Лимиты** - ограничение размера JSON (10KB)

---

## Будущие улучшения

Возможные направления развития:

1. **Аутентификация** - добавить JWT/OAuth
2. **Rate Limiting** - ограничение частоты запросов
3. **Аудит** - логирование всех операций
4. **Webhooks** - уведомления о событиях
5. **Кэширование** - Redis для балансов
6. **Метрики** - Prometheus/Grafana
7. **API версионирование** - /v2/points/...
8. **GraphQL** - альтернативный API
9. **gRPC** - для внутренних сервисов
10. **Фоновая очистка** - удаление старых истекших записей

---

## Вопросы и ответы

**Q: Почему не удаляются истекшие баллы физически?**
A: Они просто игнорируются в запросах. Физическое удаление можно сделать фоновым процессом если нужно.

**Q: Почему FIFO а не LIFO?**
A: FIFO справедливее - сначала сгорают старые баллы, пользователь успевает использовать новые.

**Q: Можно ли изменить TTL после начисления?**
A: В текущей версии нет, но можно добавить endpoint для этого.

**Q: Что если резервирование "повисло" (не commit и не rollback)?**
A: Можно добавить timeout для резервирований и автоматический rollback.

**Q: Сколько баллов может быть у пользователя?**
A: Ограничено типом int в PostgreSQL (~2 млрд), можно использовать bigint.

---

## Контакты

Для вопросов и предложений создавайте issues в репозитории.
