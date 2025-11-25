# Быстрый старт за 5 минут

## Шаг 1: Создание БД (1 минута)

```bash
# Подключитесь к PostgreSQL
psql -U postgres

# В psql выполните:
CREATE DATABASE itmo_ledger;
CREATE ROLE itmo_ledger WITH LOGIN PASSWORD 'Secret123';
ALTER DATABASE itmo_ledger OWNER TO itmo_ledger;
\q
```

## Шаг 2: Миграции (1 минута)

```bash
# Установите переменную окружения
export DB_DSN="postgres://itmo_ledger:Secret123@localhost/itmo_ledger?sslmode=disable"

# Примените миграции
migrate -path=./migrations -database=$DB_DSN up
```

Если у вас нет migrate CLI:
```bash
# macOS
brew install golang-migrate

# Linux
curl -L https://github.com/golang-migrate/migrate/releases/download/v4.17.0/migrate.linux-amd64.tar.gz | tar xvz
sudo mv migrate /usr/local/bin/
```

## Шаг 3: Запуск сервиса (30 секунд)

```bash
# Убедитесь что DB_DSN установлена
echo $DB_DSN

# Запустите сервис
go run ./cmd/api
```

Вы должны увидеть:
```
2025/11/25 12:00:00 starting server on :8080
```

## Шаг 4: Тестирование (2 минуты)

Откройте новый терминал и выполните:

```bash
# Установите переменную для ID пользователя
USER_ID="653F535D-10BA-4186-A05B-74493354F13B"

# 1. Добавьте 100 баллов со сроком 30 дней
curl -X POST http://localhost:8080/v1/points/add \
  -H "Content-Type: application/json" \
  -d "{
    \"user_id\": \"$USER_ID\",
    \"amount\": 100,
    \"ttl_days\": 30
  }"

# 2. Проверьте баланс
curl http://localhost:8080/v1/points/$USER_ID/balance

# 3. Списите 30 баллов
curl -X POST http://localhost:8080/v1/points/withdraw \
  -H "Content-Type: application/json" \
  -d "{
    \"user_id\": \"$USER_ID\",
    \"amount\": 30
  }"

# 4. Проверьте баланс снова (должно быть 70)
curl http://localhost:8080/v1/points/$USER_ID/balance

# 5. Проверьте сгорающие баллы
curl "http://localhost:8080/v1/points/$USER_ID/expiring?days=30"
```

## Готово!

Сервис работает! 🎉

### Что дальше?

- 📖 Читайте [API.md](API.md) для полного списка endpoints
- 🧪 Запустите тесты: `go test ./internal/data -v`
- 💡 Изучите [EXAMPLES.md](EXAMPLES.md) для примеров использования
- 🔧 Читайте [SETUP.md](SETUP.md) для детальной настройки

### Тестирование резервирования

```bash
USER_ID="653F535D-10BA-4186-A05B-74493354F13B"

# Резервируем баллы
RESPONSE=$(curl -s -X POST http://localhost:8080/v1/points/reserve \
  -H "Content-Type: application/json" \
  -d "{\"user_id\": \"$USER_ID\", \"amount\": 20}")

echo $RESPONSE

# Извлекаем reservation_id (требуется jq)
RESERVATION_ID=$(echo $RESPONSE | jq -r '.reservation_id')

# Подтверждаем резервирование
curl -X POST http://localhost:8080/v1/points/commit \
  -H "Content-Type: application/json" \
  -d "{\"reservation_id\": \"$RESERVATION_ID\"}"
```

### Просмотр данных в БД

```bash
psql -U itmo_ledger -d itmo_ledger

# В psql:
SELECT * FROM transactions WHERE user_id = '653F535D-10BA-4186-A05B-74493354F13B';
\q
```

### Остановка сервиса

Нажмите `Ctrl+C` в терминале где запущен сервис.

### Очистка данных для повторного тестирования

```bash
psql -U itmo_ledger -d itmo_ledger -c "TRUNCATE transactions;"
```
