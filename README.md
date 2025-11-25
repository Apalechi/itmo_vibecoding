# Сервис бонусных баллов интернет-магазина

> 📋 **[SUMMARY.md](SUMMARY.md)** - Полная сводка выполненных работ, тестов и документации

REST API сервис для управления бонусными баллами пользователей с поддержкой:
- ✅ Добавления баллов с TTL (время жизни)
- ✅ Списания баллов по принципу FIFO
- ✅ Получения информации о сгорающих баллах
- ✅ Двухфазного списания (резервирование/подтверждение/откат)
- ✅ Консистентности при параллельных запросах
- ✅ Персистентного хранения в PostgreSQL

## Решенные проблемы

Этот сервис решает проблемы оригинальной версии:

1. **Сгорание баллов**: Баллы теперь могут иметь TTL и автоматически не учитываются после истечения срока
2. **Race conditions**: Использованы транзакции и блокировки для консистентности при параллельных запросах
3. **Потеря баллов при сбое**: Реализован механизм резервирования (reserve/commit/rollback) для двухфазного списания

## Быстрый старт

### 1. Установка и настройка

Подробная инструкция: [SETUP.md](SETUP.md)

```bash
# Создать БД и пользователя
psql -U postgres
CREATE DATABASE itmo_ledger;
CREATE ROLE itmo_ledger WITH LOGIN PASSWORD 'Secret123';
ALTER DATABASE itmo_ledger OWNER TO itmo_ledger;

# Установить переменную окружения
export DB_DSN="postgres://itmo_ledger:Secret123@localhost/itmo_ledger?sslmode=disable"

# Применить миграции
migrate -path=./migrations -database=$DB_DSN up

# Запустить сервис
go run ./cmd/api
```

### 2. Примеры использования

```bash
# Добавить баллы со сроком жизни 30 дней
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
    "amount": 100,
    "ttl_days": 30
  }'

# Проверить баланс
curl http://localhost:8080/v1/points/653F535D-10BA-4186-A05B-74493354F13B/balance

# Списать баллы
curl -X POST http://localhost:8080/v1/points/withdraw \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
    "amount": 50
  }'

# Проверить сгорающие баллы в ближайшие 7 дней
curl "http://localhost:8080/v1/points/653F535D-10BA-4186-A05B-74493354F13B/expiring?days=7"
```

## Документация

- 📖 [API Documentation](API.md) - Полное описание всех endpoints
- 🚀 [Setup Guide](SETUP.md) - Пошаговая инструкция по установке
- 🧪 [Testing Guide](TESTING.md) - Руководство по тестированию

## API Endpoints

| Метод | Endpoint | Описание |
|-------|----------|----------|
| POST | `/v1/points/add` | Добавить баллы |
| POST | `/v1/points/withdraw` | Списать баллы |
| GET | `/v1/points/:id/balance` | Получить баланс |
| GET | `/v1/points/:id/expiring` | Получить сгорающие баллы |
| POST | `/v1/points/reserve` | Зарезервировать баллы |
| POST | `/v1/points/commit` | Подтвердить резервирование |
| POST | `/v1/points/rollback` | Отменить резервирование |

## Требования

- PostgreSQL 15+
- Go 1.20+
- migrate CLI

## Запуск тестов

```bash
# Создать тестовую БД
psql -U postgres -c "CREATE DATABASE itmo_ledger_test"
psql -U postgres -c "ALTER DATABASE itmo_ledger_test OWNER TO itmo_ledger"

# Применить миграции
export DB_DSN_TEST="postgres://itmo_ledger:Secret123@localhost/itmo_ledger_test?sslmode=disable"
migrate -path=./migrations -database=$DB_DSN_TEST up

# Запустить тесты
go test ./internal/data -v
```

Подробнее: [TESTING.md](TESTING.md)

## Архитектура

### База данных

Вместо хранения текущего баланса используется модель транзакций:
- Каждое начисление баллов создает запись в таблице `transactions`
- У каждой транзакции есть поле `remaining_amount` - сколько баллов осталось
- Баланс вычисляется как сумма `remaining_amount` всех активных deposit транзакций
- При списании баллы списываются по FIFO из самых старых транзакций

### Консистентность

- Используются транзакции БД для атомарности операций
- `FOR UPDATE` блокировки для предотвращения race conditions
- Индексы для быстрого поиска активных баллов

### Механизм резервирования

Решает проблему двухфазного списания:

1. **Reserve**: Баллы резервируются (создаются записи со статусом `reserved`)
2. **Business Logic**: Выполняется бизнес-логика (например, оплата)
3. **Commit/Rollback**:
   - Успех → `commit` - резервирование превращается в окончательное списание
   - Ошибка → `rollback` - баллы возвращаются пользователю

## Структура проекта

```
.
├── cmd/api/              # HTTP handlers и main
│   ├── main.go
│   ├── points.go         # Handlers для работы с баллами
│   ├── routes.go
│   └── ...
├── internal/data/        # Модели и бизнес-логика
│   ├── transactions.go
│   ├── transactions_test.go
│   └── models.go
├── migrations/           # SQL миграции
│   ├── 000001_create_balance_table.up.sql
│   ├── 000002_create_transactions_table.up.sql
│   └── ...
├── API.md               # API документация
├── SETUP.md             # Инструкция по установке
├── TESTING.md           # Руководство по тестированию
└── README.md
```

## Лицензия

MIT
