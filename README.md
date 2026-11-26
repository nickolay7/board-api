# Board API

REST API для приложения управления проектами и задачами, похожего на Jira. Сервис позволяет регистрировать пользователей, выдавать JWT-токены, создавать проекты и задачи, искать задачи с пагинацией и управлять проектами.

## Возможности

- Регистрация и вход по email и паролю. Пароли хранятся в виде хеша; успешная авторизация возвращает JWT.
- Создание проекта с ключом, названием и описанием. Получение и изменение проекта требуют JWT и проверки членства пользователя в проекте.
- Создание задач в проекте и получение задачи по ID.
- Поиск задач с фильтром по проекту и параметрами `limit`/`offset`.
- Асинхронная работа с PostgreSQL через SQLAlchemy; структура БД обновляется миграциями Alembic.

## Технологии

Python 3.12+, FastAPI, Pydantic, SQLAlchemy Async, PostgreSQL, Alembic, JWT, `uv` и Ruff.

## Запуск локально

Установите [uv](https://docs.astral.sh/uv/), [`just`](https://github.com/casey/just) и Docker Compose, затем установите зависимости:

```bash
uv sync --dev
```

Создайте `.env` в корне проекта. Для PostgreSQL из `docker-compose.yml` подойдут параметры:

```dotenv
DATABASE_URL=postgresql+asyncpg://postgres:my_pass@localhost:5433/postgres
JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRE_MINUTES=60
```

Запустите базу, примените миграции и поднимите API:

```bash
docker compose up -d postgres
uv run alembic upgrade head
just dev
```

После запуска интерактивная документация API доступна по адресу `http://127.0.0.1:8000/docs`, OpenAPI JSON — `/openapi.json`. Для остановки базы выполните `docker compose down`.

## Основные маршруты

Все маршруты имеют префикс `/v1`.

| Метод | Путь | Назначение |
| --- | --- | --- |
| `POST` | `/auth/register` | Регистрация, возвращает JWT |
| `POST` | `/auth/login` | Вход, возвращает JWT |
| `POST` | `/projects/` | Создание проекта |
| `GET` | `/projects/{project_id}` | Получение проекта (JWT) |
| `PATCH` | `/projects/{project_id}` | Изменение проекта (JWT) |
| `DELETE` | `/projects/{project_id}` | Удаление проекта |
| `POST` | `/tasks/` | Создание задачи |
| `GET` | `/tasks/{task_id}` | Получение задачи |
| `GET` | `/tasks/?project_id=1&limit=20&offset=0` | Поиск задач |

Для защищённых маршрутов передавайте токен в заголовке `Authorization: Bearer <token>`. Схемы запросов и ответов приведены в Swagger UI.

## Разработка

- `just lint` — проверка Ruff с автоматическим исправлением; проверьте изменения после запуска.
- `just format` — форматирование кода Ruff.
- `just prod` — запуск API с production-конфигурацией логирования.
- `uv run alembic upgrade head` — применение миграций БД.

Код приложения находится в `app/`: модули `projects/`, `tasks/` и `users/` разделяют HTTP-маршруты, схемы, сервисы, репозитории и модели; общие настройки и подключение к БД — в `app/core/`. Ревизии Alembic хранятся в `alembic/versions/`.
