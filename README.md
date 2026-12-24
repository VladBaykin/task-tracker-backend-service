# Task Tracker — Backend Service

Backend-сервис проекта **Task Tracker**, разработанный на Java и Spring Boot.

Проект предназначен для изучения современных практик backend-разработки: построения REST API, работы с базами данных, управления миграциями, тестирования, контейнеризации и CI/CD.

## Технологический стек

| Технология | Версия / назначение |
|---|---|
| Java | 21 LTS |
| Spring Boot | 4.2.1 |
| Gradle | 9.9.4 |
| PostgreSQL | 17 |
| Flyway | Database migrations |
| Docker | Containerization |
| GitHub Actions | CI/CD |

## Требования к окружению

Для локальной разработки необходимы:

- JDK 21;
- Docker Engine;
- Docker Compose v2 или новее;
- Git.

Gradle устанавливать отдельно не требуется: проект использует Gradle Wrapper.

Проверка установленного окружения:

```bash
java -version
docker --version
docker compose version
./gradlew --version
```

## Локальная разработка

### 1. Клонирование проекта

```bash
git clone git@github.com:VladBaykin/task-tracker-backend-service.git

cd task-tracker-backend-service
```

### 2. Настройка переменных окружения

Создать локальный файл `.env` на основе шаблона:

```bash
cp .env.example .env
```

Открыть `.env` и указать необходимые параметры:

```dotenv
POSTGRES_DB=task_tracker_backend
POSTGRES_USER=task_tracker_app
POSTGRES_PASSWORD=your_local_password
POSTGRES_PORT=5432
POSTGRES_HOST=localhost
```

Описание переменных:

| Переменная | Назначение |
|---|---|
| POSTGRES_DB | Имя базы данных |
| POSTGRES_USER | Пользователь PostgreSQL |
| POSTGRES_PASSWORD | Пароль пользователя |
| POSTGRES_PORT | Порт PostgreSQL на хосте |
| POSTGRES_HOST | Хост PostgreSQL для приложения |

**Важно:**
- Файл `.env` содержит локальные настройки и секреты.
- Файл `.env` исключён из Git через `.gitignore`.
- Для новых разработчиков используется `.env.example`.
- Реальные пароли и другие секреты нельзя добавлять в репозиторий.

### 3. Запуск PostgreSQL

PostgreSQL запускается отдельно от Spring Boot через Docker Compose.

```bash
docker compose \
  --env-file .env \
  -f docker/postgres/docker-compose.yml \
  up -d
```

Проверить состояние контейнера:

```bash
docker compose \
  --env-file .env \
  -f docker/postgres/docker-compose.yml \
  ps
```

Контейнер должен находиться в состоянии `healthy`.

Посмотреть логи PostgreSQL:

```bash
docker compose \
  --env-file .env \
  -f docker/postgres/docker-compose.yml \
  logs -f postgres
```

Данные PostgreSQL сохраняются в именованном Docker volume `postgres_data`. Это позволяет сохранять данные между перезапусками контейнера.

### 4. Запуск приложения

Spring Boot получает параметры подключения к PostgreSQL из переменных окружения.

Перед запуском приложения необходимо загрузить переменные из `.env` в текущую сессию терминала:

```bash
set -a
source .env
set +a
```

Запустить приложение:

```bash
./gradlew bootRun
```

При запуске Spring Boot:
1. Устанавливает соединение с PostgreSQL.
2. Инициализирует Flyway.
3. Проверяет доступные миграции.
4. Применяет ещё не выполненные миграции.
5. Записывает информацию о выполненных миграциях в `flyway_schema_history`.

### 5. Миграции базы данных

Миграции хранятся в каталоге:

```text
src/main/resources/db/migration/
```

Формат имени миграции:

```text
V<version>__<description>.sql
```

Пример:

```text
V1__create_schema_version_test.sql
```

Правила работы с миграциями:

- Каждое изменение схемы БД оформляется отдельной миграцией.
- Уже применённые миграции не редактируются.
- Для новых изменений создаются новые миграции.
- Flyway автоматически применяет новые миграции при старте приложения.

Информация о выполненных миграциях хранится в таблице:

```text
flyway_schema_history
```

### 6. Запуск тестов

Перед запуском тестов необходимо убедиться, что PostgreSQL запущен и переменные окружения загружены.

```bash
set -a
source .env
set +a

./gradlew test
```

Полная сборка проекта:

```bash
./gradlew clean build
```

Отчёт о тестировании:

```text
build/reports/tests/test/index.html
```

### 7. Остановка PostgreSQL

Остановить и удалить контейнер:

```bash
docker compose \
  --env-file .env \
  -f docker/postgres/docker-compose.yml \
  down
```

Данные при этом сохраняются в Docker volume.

Для полного удаления контейнера вместе с данными PostgreSQL:

```bash
docker compose \
  --env-file .env \
  -f docker/postgres/docker-compose.yml \
  down -v
```

**Внимание:** команда `down -v` удаляет volume и все сохранённые в нём данные. Использовать её следует только при необходимости полностью сбросить локальную базу данных.

## Структура проекта

```text
task-tracker-backend-service/
├── docker/
│   └── postgres/
│       └── docker-compose.yml
├── gradle/
│   ├── wrapper/
│   └── libs.versions.toml
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/tasktracker/
│   │   │       └── tasktrackerbackendservice/
│   │   │           └── TaskTrackerBackendServiceApplication.java
│   │   └── resources/
│   │       ├── db/
│   │       │   └── migration/
│   │       │       └── V1__create_schema_version_test.sql
│   │       └── application.yaml
│   └── test/
│       └── java/
├── .env.example
├── .gitignore
├── build.gradle
├── settings.gradle
├── gradlew
└── gradlew.bat
```

## Архитектурные принципы

При разработке проекта используются следующие принципы:

- **Database per Service** — каждый микросервис владеет собственной базой данных.
- **Database migrations** — изменения схемы БД управляются через Flyway.
- **Configuration externalization** — конфигурация и секреты передаются через переменные окружения.
- **Separation of concerns** — инфраструктурные компоненты отделены от бизнес-логики.

Для локальной разработки используется один экземпляр PostgreSQL. В дальнейшем каждый микросервис будет иметь собственную базу данных.

## Текущий статус реализации

- [x] TASK-001 — Инициализация Backend Service.
- [x] TASK-002 — Подключение PostgreSQL и Flyway.


Структура будет дополняться по мере реализации функциональности.
