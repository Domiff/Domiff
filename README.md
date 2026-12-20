# Dmitriy Levykin

**Backend Developer — Python**

I build web services and APIs: async-first applications with a clear separation
between transport, business logic and data access, covered by tests and shipped
in Docker. My focus is on predictable architecture, explicit contracts and code
that behaves the same in production as it does locally.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

---

## Technologies

| Area | Stack |
| ----------------- | -------------------------------------------------------------- |
| **Backend**       | Python · FastAPI · Django / DRF · Strawberry (GraphQL) · aiogram 3 |
| **Data**          | PostgreSQL · Redis · SQLAlchemy 2 · Alembic · Qdrant · S3 |
| **Messaging**     | RabbitMQ |
| **Tasks**         | Taskiq · Celery |
| **Auth**          | JWT (RS256) · refresh rotation · Redis blocklist |
| **Tooling**       | pytest · ruff · pre-commit · uv |
| **Infra**         | Docker Compose · Caddy · Grafana · Loki |

---

## Featured Projects

### ToDo — tasks across API, Telegram and an AI assistant

Five repositories, one system: [todo-api](https://github.com/Domiff/todo-api) holds
the tasks, [todo-auth](https://github.com/Domiff/todo-auth) issues the tokens,
[todo-ai](https://github.com/Domiff/todo-ai) answers questions about those tasks,
[todo-bot](https://github.com/Domiff/todo-bot) is the Telegram client, and
[todo-infrastructure](https://github.com/Domiff/todo-infrastructure) is the shared
Postgres, Redis, RabbitMQ, Qdrant and Caddy stack.

- **Identity is a separate service** — register and login live in todo-auth. Access
  tokens are RS256 JWTs (15 minutes), refresh tokens rotate in an httpOnly cookie
  behind a CSRF double submit, and a second use of the same refresh is rejected in
  Redis (`SET NX`). Downstream services only call `POST /auth/verify`. A hard delete
  writes a transactional outbox row; a relay publishes `todo.user.deleted.v1`, and
  todo-api drops that user's tasks.
- **Task changes are events, not callbacks** — create, update and delete in todo-api
  publish CloudEvents onto RabbitMQ. todo-bot notifies the owner; todo-ai indexes
  the task. A Celery Beat job emits the same event when a deadline passes. Full-text
  search is PostgreSQL `tsvector` with a GIN index, not an `icontains` scan.
- **Answers come from the user's own tasks** — todo-ai consumes the queue, embeds
  title, body and category with FastEmbed, and stores points in Qdrant filtered by
  `user_id`. A question retrieves the nearest tasks, the LLM (OpenRouter) is told to
  use only those, and the turn is saved. If only status or deadline change, the
  vector is left alone and the payload is updated.
- **The bot is a client, not a second backend** — multi-step forms are aiogram-dialog
  FSMs stored in Redis, so a half-filled form survives a restart. The bot refreshes
  JWTs itself against todo-auth.

`Django` · `DRF` · `FastAPI` · `JWT (RS256)` · `RabbitMQ` · `CloudEvents` ·
`Qdrant` · `Taskiq` · `Celery` · `aiogram 3` · `Caddy` · `PostgreSQL` · `Redis`

---

### [cafe](https://github.com/Domiff/cafe) — website and back office for a coffee shop

A full-stack FastAPI application: a public site plus an admin panel where every
piece of content is editable — menu, categories, prices, photos, landing copy,
the staff directory and the wording of every transactional email.

- **Two independent authentication contours** — JWT bearer tokens for customer API
  accounts (fastapi-users), and session cookies with role-based access for staff.
  Sections a role cannot open disappear from the sidebar entirely.
- **Transactional email** — verification, welcome and password reset — sent from a
  Taskiq worker over RabbitMQ, so a slow SMTP server never holds up a request.
  Message copy lives in the database and is edited without a deploy.
- **Two-level Redis caching** — rendered HTML per URL, invalidated on edit instead of
  waiting for a TTL, plus shared header/footer data injected via a context processor.
- **Image uploads to S3-compatible storage** — the database keeps object keys, the
  templates render full URLs.
- **Split by domain, not by file type** — `core` and `admin` hold no domain knowledge
  and lift into another project unchanged; each feature lives in one folder.

`FastAPI` · `SQLAlchemy 2 (async)` · `Alembic` · `SQLAdmin` · `fastapi-users` ·
`Taskiq` · `RabbitMQ` · `Redis` · `S3` · `Jinja2` · `PostgreSQL` · `Docker Compose`

---

### [blog](https://github.com/Domiff/blog) — blog API behind a GraphQL schema

A FastAPI service where REST covers only authentication and the whole domain —
posts, comments and profiles — is exposed through a single GraphQL schema.

- **DataLoaders against N+1** — related fields such as `Post.author`, `Profile.posts` and
  the comment counts batch every key requested at one level of the query into a single
  `IN (...)` or `GROUP BY` statement, so the number of SQL queries stays flat as the
  result grows.
- **Ownership checked per mutation** — a post or comment can only be edited, published or
  deleted by the profile that owns it, while queries stay public.
- **Tokens that can actually be revoked** — RS256 JWTs with a 15-minute access token and a
  30-day refresh, plus a Redis blocklist, so a logout takes effect at once instead of
  waiting out the expiry.
- **An explicit error boundary** — application errors carry a code in `extensions.code`,
  unexpected ones are masked and left only in the logs, and any request with errors rolls
  back its transaction.
- **Domain modules own their GraphQL layer** — `auth`, `profile` and `blog` each keep their
  models, repository, types, mutations, loaders and admin views together.

`FastAPI` · `Strawberry GraphQL` · `AuthX` · `JWT (RS256)` · `SQLAlchemy 2 (async)` ·
`Alembic` · `PostgreSQL` · `Redis` · `SQLAdmin`

---

## Other Projects

| Project | Description | Stack |
| ------- | ----------- | ----- |
| **[realtime-messenger](https://github.com/Domiff/realtime-messenger)** | Messenger backend: chats with roles, message history over REST and live delivery over WebSockets. Frames are persisted and published on Redis pub/sub, so a connection is not tied to the worker that accepted it. The WS handshake reads the token from the query string; refresh lives in an httpOnly cookie and rotates on use. Every auth failure is the same `401`. | FastAPI · WebSockets · Redis pub/sub · SQLAlchemy 2 · PostgreSQL |
| **[tarot-cards](https://github.com/Domiff/tarot-cards)** | Telegram bot for the Rider–Waite–Smith deck, with every card, daily reading and history chapter authored in a separate admin panel. The bot and the admin are independent processes sharing only the database; admin forms cap text at Telegram's 4096-character limit; Redis cache is dropped on save. | aiogram 3 · SQLAdmin · SQLAlchemy 2 · Redis · PostgreSQL |
| **[crypto-api](https://github.com/Domiff/crypto-api)** | Deribit index price tracker: a Taskiq scheduler pulls BTC and ETH tickers over HTTP on an interval, stores them in PostgreSQL, and exposes a read-only FastAPI. Failed fetches retry with delay; Redis is the broker. | FastAPI · Taskiq · Redis · PostgreSQL |

---

## Contacts

- Telegram — [@TYGDYK](https://t.me/TYGDYK)
- Email — [dmlegasy@gmail.com](mailto:dmlegasy@gmail.com)
- GitHub — [Domiff](https://github.com/Domiff)
