# SSO Auth Service

Небольшой SSO/Auth-сервис на Go, который предоставляет gRPC API для регистрации пользователей, входа в приложение и проверки административных прав пользователя.

Проект состоит из двух Go-модулей:

- `sso/` - основное приложение: gRPC-сервер, бизнес-логика авторизации, SQLite-хранилище, миграции и тесты.
- `protos/` - protobuf-контракты и сгенерированный Go-код для gRPC API.

## Что делает сервис

Сервис реализует gRPC-сервис `Auth` с методами:

- `Register` - создает нового пользователя по email и паролю.
- `Login` - проверяет email, пароль и `app_id`, после чего возвращает JWT.
- `IsAdmin` - проверяет, является ли пользователь администратором.

Пароли не сохраняются в открытом виде: перед записью в базу они хешируются через `bcrypt`. JWT подписывается секретом приложения, который хранится в таблице `apps`, и содержит `uid`, `email`, `app_id` и срок действия `exp`.

## Технологии

- Go 1.25
- gRPC
- Protocol Buffers
- SQLite
- JWT
- bcrypt
- golang-migrate
- slog для логирования

## Структура проекта

```text
.
├── protos/
│   ├── proto/sso/sso.proto        # gRPC/protobuf-контракт Auth API
│   ├── gen/go/sso/                # сгенерированный Go-код
│   └── go.mod                     # модуль github.com/MIZHT/sso-protos
└── sso/
    ├── cmd/sso/main.go            # точка входа gRPC-сервера
    ├── cmd/migrator/main.go       # запуск миграций
    ├── config/local.yaml          # локальная конфигурация
    ├── internal/app/              # сборка приложения
    ├── internal/grpc/auth/        # gRPC handlers
    ├── internal/service/auth/     # бизнес-логика авторизации
    ├── internal/storage/sqlite/   # SQLite-реализация хранилища
    ├── internal/lib/jwt/          # генерация JWT
    ├── migrations/                # SQL-миграции
    └── tests/                     # интеграционные тесты gRPC API
```

## Конфигурация

Пример локальной конфигурации находится в `sso/config/local.yaml`:

```yaml
env: "local"
storage_path: "./storage/sso.db"
token_ttl: 1h
grpc:
  port: 44044
  timeout: 5s
```

Путь к конфигу передается через флаг `--config` или переменную окружения `CONFIG_PATH`.

## Запуск

Перейдите в модуль приложения:

```bash
cd sso
```

Установите зависимости:

```bash
go mod download
```

Примените миграции:

```bash
go run ./cmd/migrator \
  --storage-path=./storage/sso.db \
  --migrations-path=./migrations
```

Запустите gRPC-сервер:

```bash
go run ./cmd/sso/main.go --config=./config/local.yaml
```

По умолчанию сервер слушает порт `44044`.

## Protobuf

Контракт API находится в `protos/proto/sso/sso.proto`.

Для регенерации Go-кода используется Taskfile:

```bash
cd protos/proto
task generate
```

Команда запускает `protoc` и обновляет файлы в `protos/gen/go`.

## Тесты

В проекте есть интеграционные тесты для сценариев регистрации и логина:

- успешная регистрация и вход;
- повторная регистрация существующего пользователя;
- ошибки валидации при пустом email, пароле или `app_id`;
- проверка содержимого JWT.

Тесты ожидают доступный gRPC-сервер и конфигурацию через `CONFIG_PATH` или файл `sso/config/local_tests.yaml`.

```bash
cd sso
CONFIG_PATH=./config/local.yaml go test ./...
```

## Основной сценарий работы

1. Клиент вызывает `Register` и передает email и пароль.
2. Сервис хеширует пароль и сохраняет пользователя в SQLite.
3. Клиент вызывает `Login` с email, паролем и ID приложения.
4. Сервис проверяет учетные данные, находит приложение и выпускает JWT.
5. Другие сервисы могут использовать JWT для идентификации пользователя и приложения.
6. При необходимости клиент вызывает `IsAdmin`, чтобы проверить admin-флаг пользователя.
