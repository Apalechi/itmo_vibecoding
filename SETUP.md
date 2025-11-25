# Инструкция по установке и запуску сервиса бонусных баллов

## Требования

- PostgreSQL 15 или выше
- Go 1.20 или выше
- migrate CLI для миграций БД

## Шаг 1: Установка PostgreSQL

Убедитесь, что у вас установлен PostgreSQL 15 или выше.

```bash
# Проверка версии
psql --version
```

## Шаг 2: Создание базы данных и пользователя

Подключитесь к PostgreSQL как суперпользователь:

```bash
psql -U postgres
```

Выполните следующие SQL команды:

```sql
-- Создание базы данных
CREATE DATABASE itmo_ledger;

-- Создание роли для приложения
CREATE ROLE itmo_ledger WITH LOGIN PASSWORD 'Secret123';

-- Передача прав новому пользователю
ALTER DATABASE itmo_ledger OWNER TO itmo_ledger;

-- Выход
\q
```

## Шаг 3: Создание тестовой базы данных (опционально)

Если вы хотите запускать тесты:

```sql
-- Подключитесь снова к PostgreSQL
psql -U postgres

-- Создание тестовой базы данных
CREATE DATABASE itmo_ledger_test;

-- Передача прав
ALTER DATABASE itmo_ledger_test OWNER TO itmo_ledger;

\q
```

## Шаг 4: Установка migrate CLI

### macOS

```bash
brew install golang-migrate
```

### Linux

```bash
curl -L https://github.com/golang-migrate/migrate/releases/download/v4.17.0/migrate.linux-amd64.tar.gz | tar xvz
sudo mv migrate /usr/local/bin/
```

### Windows

Скачайте бинарный файл с [GitHub Releases](https://github.com/golang-migrate/migrate/releases)

## Шаг 5: Настройка переменных окружения

Создайте файл `.env` в корне проекта (или экспортируйте переменную):

```bash
export DB_DSN="postgres://itmo_ledger:Secret123@localhost/itmo_ledger?sslmode=disable"
```

Или для Windows:

```cmd
set DB_DSN=postgres://itmo_ledger:Secret123@localhost/itmo_ledger?sslmode=disable
```

## Шаг 6: Применение миграций

Из корневой директории проекта:

```bash
# Установка переменной окружения (если не сделали это в шаге 5)
export DB_DSN="postgres://itmo_ledger:Secret123@localhost/itmo_ledger?sslmode=disable"

# Применение миграций
migrate -path=./migrations -database=$DB_DSN up
```

Для тестовой базы данных:

```bash
export DB_DSN_TEST="postgres://itmo_ledger:Secret123@localhost/itmo_ledger_test?sslmode=disable"
migrate -path=./migrations -database=$DB_DSN_TEST up
```

Проверка что миграции применились:

```bash
# Подключение к БД
psql -U itmo_ledger -d itmo_ledger

# Проверка таблиц
\dt

# Должны увидеть таблицы: balances, transactions, schema_migrations
# Выход
\q
```

## Шаг 7: Установка зависимостей Go

```bash
go mod download
```

## Шаг 8: Запуск сервиса

```bash
# Убедитесь что переменная DB_DSN установлена
export DB_DSN="postgres://itmo_ledger:Secret123@localhost/itmo_ledger?sslmode=disable"

# Запуск сервиса
go run ./cmd/api
```

Сервис будет доступен на `http://localhost:8080`

Вы должны увидеть сообщение:

```
2025/11/25 12:00:00 starting server on :8080
```

## Шаг 9: Проверка работоспособности

Откройте новый терминал и выполните тестовый запрос:

```bash
# Добавление баллов
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "653F535D-10BA-4186-A05B-74493354F13B",
    "amount": 100,
    "ttl_days": 30
  }'

# Проверка баланса
curl http://localhost:8080/v1/points/653F535D-10BA-4186-A05B-74493354F13B/balance
```

## Устранение неполадок

### Ошибка подключения к БД

Если видите ошибку `connection refused`:

1. Проверьте что PostgreSQL запущен: `pg_ctl status`
2. Проверьте настройки в `pg_hba.conf`
3. Убедитесь что используете правильный порт (по умолчанию 5432)

### Ошибка аутентификации

Если видите ошибку `password authentication failed`:

1. Проверьте пароль в connection string
2. Проверьте что роль создана правильно: `psql -U postgres -c "\du"`

### Миграции не применяются

Если миграции не применяются:

1. Проверьте что переменная `DB_DSN` установлена правильно: `echo $DB_DSN`
2. Проверьте что migrate CLI установлен: `migrate -version`
3. Проверьте формат connection string

### Порт уже занят

Если порт 8080 уже используется, запустите с другим портом:

```bash
go run ./cmd/api -port=8081
```

## Остановка сервиса

Нажмите `Ctrl+C` в терминале где запущен сервис.

## Откат миграций (при необходимости)

Для отката всех миграций:

```bash
migrate -path=./migrations -database=$DB_DSN down
```

Для отката последней миграции:

```bash
migrate -path=./migrations -database=$DB_DSN down 1
```
