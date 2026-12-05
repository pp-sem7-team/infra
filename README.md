# GitMind

Проект **GitMind** представляет собой веб-сервис на базе ИИ для сопровождения Git workflow и накопления контекста разработки.
Сервис анализирует diff на каждом этапе работы над задачей, формирует структурированные описания изменений и предлагает сообщения коммитов в формате Conventional Commits.
Когда работа над задачей завершена, история изменений ветки используется для генерации заголовка и описания Pull Request.

В этом репозитории находится конфигурация Docker Compose для локального запуска всего проекта.

Контракты HTTP API и RabbitMQ, а также форматы данных AI-сервиса описаны в [документации проекта](https://github.com/pp-sem7-team/docs).

## Архитектура

Frontend предоставляет веб-интерфейс и обращается к backend через HTTP API.
Backend хранит данные в PostgreSQL и отправляет задачи в RabbitMQ.
AI-сервис получает задачи из RabbitMQ, обращается к языковой модели через Groq API и публикует результаты через тот же брокер.

```mermaid
flowchart TD
    frontend["Frontend<br/>(React + TypeScript)"] -->|HTTP API| backend["Backend<br/>(Go + Gin)"]
    backend <--> rabbitmq[RabbitMQ]
    backend --> postgres[(PostgreSQL)]
    rabbitmq <--> ai["AI-сервис<br/>(Python)"]
    ai --> groq["Groq API"]
```

## Запуск

### Подготовка

Для запуска необходимы Docker и Docker Compose.

Клонируйте репозитории в одну папку:

```bash
git clone https://github.com/pp-sem7-team/infra.git
git clone https://github.com/pp-sem7-team/frontend.git
git clone https://github.com/pp-sem7-team/backend.git
git clone https://github.com/pp-sem7-team/ai-service.git
```

### Настройка окружения

Перейдите в папку `infra` и скопируйте шаблон файла `.env`:

```bash
cd infra
cp .env.example .env
```

Укажите для переменной `JWT_SECRET` в файле `.env` значение длиной не менее 32 байт.
Сгенерировать случайный секрет можно командами ниже.

Linux и macOS:

```bash
openssl rand -hex 32
```

Windows PowerShell:

```powershell
$bytes = [byte[]]::new(32); [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes); [BitConverter]::ToString($bytes).Replace('-', '').ToLowerInvariant()
```

Укажите значение `GROQ_API_KEY` в файле `.env`.
Для получения ключа нужно войти в Groq Console, открыть [API Keys](https://console.groq.com/keys) и нажать **Create API Key**.

Остальные настройки описаны в разделе [Переменные окружения](#переменные-окружения).

### Запуск и остановка

Запустите проект:

```bash
docker compose up --build
```

По умолчанию веб-интерфейс доступен на http://localhost:5173, а API - на http://localhost:8080.

Для повторного запуска используйте:

```bash
docker compose up
```

Для остановки выполните команду:

```bash
docker compose down
```

Данные будут сохранены в томах Docker.

Чтобы удалить локальные данные PostgreSQL и RabbitMQ, выполните команду:

```bash
docker compose down -v
```

## Переменные окружения

Примеры значений приведены в шаблоне [`.env.example`](.env.example).
Назначение переменных окружения описано в таблице ниже.

| Переменная | Назначение |
|---|---|
| `FRONTEND_PORT` | Порт веб-интерфейса на `localhost`. |
| `BACKEND_PORT` | Порт HTTP API на `localhost`. |
| `POSTGRES_DB` | Имя базы данных. |
| `POSTGRES_USER` | Имя пользователя PostgreSQL. |
| `POSTGRES_PASSWORD` | Пароль пользователя PostgreSQL. |
| `RABBITMQ_USER` | Имя пользователя RabbitMQ. |
| `RABBITMQ_PASSWORD` | Пароль пользователя RabbitMQ. |
| `RABBITMQ_PREFETCH` | Максимум неподтверждённых сообщений на одного consumer'а backend'а. |
| `GENERATION_TIMEOUT` | Время ожидания результата генерации на стороне backend'а. |
| `RAW_DIFF_MAX_BYTES` | Максимальный размер diff в байтах. |
| `OUTBOX_RETENTION` | Срок хранения опубликованных команд и команд с исчерпанными попытками отправки. |
| `LOG_LEVEL` | Уровень логирования backend'а. |
| `MODEL_NAME` | Идентификатор модели в Groq API. |
| `GENERATION_DEADLINE_SECONDS` | Общий дедлайн генерации в AI-сервисе в секундах, включая повторные попытки. Должен быть меньше `GENERATION_TIMEOUT`. |
| `JWT_SECRET` | Секрет для подписи JWT. |
| `GROQ_API_KEY` | Ключ доступа к Groq API. |
