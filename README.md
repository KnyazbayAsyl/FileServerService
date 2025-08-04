# FileServerService

**FileServerService** — современный микросервис для хранения, управления и раздачи файлов с поддержкой авторизации, публичного доступа, предпросмотра и интеграцией с MinIO и PostgreSQL.

---

## 🚀 Возможности

- Загрузка, скачивание и удаление файлов
- Публичный и приватный доступ к файлам
- JWT-аутентификация пользователей
- Хранение метаданных в PostgreSQL
- Хранение файлов в MinIO (S3-совместимое хранилище)
- Предпросмотр файлов (например, изображений)
- Гибкая настройка через переменные окружения
- Чистая архитектура и расширяемость

---

## 🛠️ Стек технологий

- **Go** (1.23+)
- **PostgreSQL** (рекомендуется 15+)
- **MinIO** (S3-совместимое хранилище)
- **GORM** (ORM для Go)
- **Chi** (маршрутизатор HTTP)
- **JWT** (аутентификация)
- **Zap** (логирование)
- **Docker** и **Docker Compose** (опционально)
- **GitHub Actions** (пример CI/CD)

---

## ⚡ Быстрый старт

1. **Клонируйте репозиторий и установите зависимости:**
   ```bash
   git clone https://github.com/yourusername/FileServerService.git
   cd FileServerService
   go mod download
   ```
2. **Создайте файл `.env` в корне проекта:**
   ```env
   APP_ENV=development
   SERVER_PORT=8080
   JWT_SECRET=your_super_secret_jwt_key
   DB_HOST=localhost
   DB_PORT=5432
   DB_USER=postgres
   DB_PASSWORD=postgres
   DB_NAME=fileserver_db
   MINIO_ENDPOINT=localhost:9000
   MINIO_ACCESS_KEY=minioadmin
   MINIO_SECRET_KEY=minioadmin
   MINIO_USE_SSL=false
   ```
3. **Запустите приложение:**
   ```bash
   go run cmd/fileserver/main.go
   ```
4. **(Опционально) Запуск через Docker Compose:**
   ```bash
   docker-compose -f build/docker-compose.yml up --build
   ```

---

## 🐳 Docker

1. **Dockerfile** и **docker-compose.yml** находятся в папке `build/`.
2. Для запуска всех сервисов используйте:
   ```bash
   docker-compose -f build/docker-compose.yml up --build
   ```
3. Для остановки:
   ```bash
   docker-compose -f build/docker-compose.yml down
   ```
4. Доступ:
    - Приложение: http://localhost:8080
    - MinIO Console: http://localhost:9001
    - PostgreSQL: localhost:5432

---

## 🔄 Миграции базы данных

- Миграции хранятся в папке `migrations/`.
- Для применения миграций используйте любой совместимый инструмент (например, [golang-migrate](https://github.com/golang-migrate/migrate)):
  ```bash
  migrate -path ./migrations -database "postgres://postgres:postgres@localhost:5432/fileserver_db?sslmode=disable" up
  ```
- В Docker Compose миграции можно автоматически применять через volume:
  ```yaml
  volumes:
    - ../migrations:/docker-entrypoint-initdb.d
  ```

---

## ⚙️ CI/CD (GitHub Actions)

Пример workflow `.github/workflows/ci.yml`:
```yaml
name: Go CI
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
jobs:
  build:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: fileserver_db
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.23'
      - name: Install dependencies
        run: go mod download
      - name: Run tests
        run: go test ./...
```

---

## 📁 Структура проекта

```
.
├── cmd/fileserver/         # Точка входа приложения
├── internal/
│   ├── config/             # Конфигурация
│   ├── http/
│   │   ├── handler/        # HTTP-обработчики
│   │   ├── middleware/     # Мидлвари
│   │   ├── router/         # Маршруты
│   ├── model/              # Модели данных
│   ├── repository/         # Работа с БД
│   ├── service/            # Бизнес-логика
│   └── storage/            # Работа с MinIO
├── migrations/             # Миграции БД
├── build/                  # Dockerfile и docker-compose.yml
├── go.mod, go.sum
└── README.md
```

---

## 🔑 Основные API-эндпоинты

### Публичные
- `GET /health` — Проверка состояния сервиса
- `GET /public/{id}` — Скачать публичный файл

### Защищённые (JWT)
- `POST /files` — Загрузка файла (multipart/form-data, поле file)
- `GET /files` — Список файлов пользователя
- `GET /files/{id}` — Получить метаинформацию о файле
- `DELETE /files/{id}` — Удалить файл
- `GET /files/{id}/download` — Скачать файл
- `GET /files/{id}/preview` — Предпросмотр файла (inline)
- `PATCH /files/{id}/visibility` — Изменить публичность файла

**Заголовок авторизации:**
```
Authorization: Bearer <ваш JWT токен>
```

#### Пример загрузки файла
```bash
curl -X POST http://localhost:8080/files \
  -H "Authorization: Bearer <ваш JWT токен>" \
  -F "file=@/path/to/file.jpg"
```

---

## 🗂️ Модель данных File

```go
type File struct {
    ID          uuid.UUID
    CreatedAt   time.Time
    UpdatedAt   time.Time
    Name        string
    Size        int64
    ContentType string
    Path        string
    UserID      uuid.UUID
    UploadedAt  time.Time
    IsPublic    bool
    URL         string
}
```

---

## ⚙️ Переменные окружения

| Переменная         | Описание                        | Значение по умолчанию      |
|--------------------|---------------------------------|----------------------------|
| APP_ENV            | Окружение (development/...)     | development                |
| SERVER_PORT        | Порт сервера                    | 8080                       |
| JWT_SECRET         | Секрет для JWT                  | (установите свой!)         |
| DB_HOST            | Хост PostgreSQL                 | localhost                  |
| DB_PORT            | Порт PostgreSQL                 | 5432                       |
| DB_USER            | Пользователь PostgreSQL         | postgres                   |
| DB_PASSWORD        | Пароль PostgreSQL               | postgres                   |
| DB_NAME            | Имя базы данных                 | fileserver_db              |
| MINIO_ENDPOINT     | Адрес MinIO                     | localhost:9000             |
| MINIO_ACCESS_KEY   | Ключ доступа MinIO              | minioadmin                 |
| MINIO_SECRET_KEY   | Секретный ключ MinIO            | minioadmin                 |
| MINIO_USE_SSL      | Использовать SSL для MinIO      | false                      |

---

## 🧪 Тестирование

```bash
go test ./...
```

---

## 🤝 Вклад и лицензия

- Приветствуются pull request'ы и issue!
- Лицензия: MIT

---
