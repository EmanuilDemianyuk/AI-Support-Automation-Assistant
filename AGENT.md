# AGENT.md

## Project Overview

Project: **AI Support & Automation Assistant**

Production-style AI automation backend with:

- Telegram Bot integration
- FastAPI backend
- OpenAI integration
- intent classification
- workflow automation via n8n
- PostgreSQL persistence
- async architecture
- Dockerized infrastructure

Primary goals:

- portfolio-grade backend architecture
- AI integrations
- automation workflows
- scalable async services
- clean production-ready codebase

---

# Core Stack

## Backend

- Python 3.12+
- FastAPI
- SQLAlchemy 2.0 Async
- Alembic
- PostgreSQL
- Pydantic v2
- httpx
- uvicorn

## AI

- OpenAI API
- Structured Outputs
- Prompt Engineering

## Automation

- n8n
- webhooks

## Infrastructure

- Docker
- Docker Compose

## Optional

- Redis
- Celery / RQ
- JWT Auth
- Vector DB
- LangChain
- Streaming responses

---

# Architecture Principles

## Mandatory Architecture Rules

Use:

- layered architecture
- service layer
- repository pattern
- dependency injection
- async-first architecture

Avoid:

- fat routers
- business logic inside endpoints
- direct DB access from routes
- sync I/O inside async routes
- global mutable state

---

# Project Structure

Use domain-oriented structure.

```text
app/
├── api/
│   ├── telegram/
│   ├── ai/
│   ├── admin/
│   └── health/
│
├── core/
│   ├── config.py
│   ├── logging.py
│   ├── security.py
│   ├── exceptions.py
│   └── constants.py
│
├── db/
│   ├── base.py
│   ├── session.py
│   └── migrations/
│
├── models/
│   ├── user.py
│   ├── chat.py
│   ├── message.py
│   └── task.py
│
├── repositories/
│   ├── user_repository.py
│   ├── chat_repository.py
│   ├── message_repository.py
│   └── task_repository.py
│
├── schemas/
│   ├── telegram.py
│   ├── ai.py
│   ├── chat.py
│   └── message.py
│
├── services/
│   ├── ai_service.py
│   ├── telegram_service.py
│   ├── workflow_service.py
│   ├── chat_service.py
│   └── intent_service.py
│
├── integrations/
│   ├── openai_client.py
│   ├── telegram_client.py
│   └── n8n_client.py
│
├── workers/
│   └── tasks.py
│
├── utils/
│   ├── prompts.py
│   ├── validators.py
│   └── helpers.py
│
└── main.py
```

---

# Async Rules

## Mandatory

Use async everywhere:

- routes
- repositories
- services
- external API calls
- DB access

Correct:

```python
async def process_message():
    await asyncio.sleep(1)
```

Wrong:

```python
async def process_message():
    time.sleep(1)
```

## Never Block Event Loop

Forbidden inside async routes:

- requests
- psycopg2 sync calls
- time.sleep()
- sync OpenAI clients
- CPU-heavy operations

If sync SDK is unavoidable:

```python
from fastapi.concurrency import run_in_threadpool

await run_in_threadpool(sync_function)
```

---

# FastAPI Standards

## Routes

Routes should:

- validate input
- call services
- return schemas

Routes must NOT:

- contain business logic
- execute SQL directly
- call OpenAI directly

Correct:

```python
@router.post("/process")
async def process_message(
    payload: MessageRequest,
    service: AIService = Depends(get_ai_service),
):
    return await service.process(payload)
```

---

# Dependency Injection

Use FastAPI dependencies extensively.

Examples:

- auth validation
- DB sessions
- Telegram validation
- user existence checks
- rate limiting

Dependencies should:

- be reusable
- be composable
- stay small

Prefer async dependencies.

---

# Pydantic Rules

## Use Pydantic Everywhere

Use Pydantic for:

- requests
- responses
- config
- validation
- structured AI outputs

Example:

```python
class IntentResult(BaseModel):
    intent: Literal[
        "support",
        "sales",
        "task",
        "summary",
        "unknown"
    ]
    confidence: float
```

## Base Settings

Split settings by domain.

Example:

- core/config.py
- integrations/openai_config.py
- telegram/config.py

Use:

```python
from pydantic_settings import BaseSettings
```

---

# Database Standards

## SQLAlchemy

Use:

- SQLAlchemy 2.0 async API
- AsyncSession
- async_sessionmaker

Avoid:

- sync SQLAlchemy sessions
- raw SQL in routes

## Naming Conventions

Tables:

- lower_case_snake_case
- singular form

Examples:

- user
- chat
- message
- support_task

Columns:

- created_at
- updated_at
- telegram_id

## Migrations

Use Alembic.

Migration rules:

- reversible
- descriptive names
- no unsafe destructive migrations

Format:

```text
2026-05-28_create_message_table.py
```

---

# Repository Pattern

Repositories:

- only data access
- no business logic

Services:

- orchestration
- workflows
- AI processing

Correct separation:

```text
Route -> Service -> Repository -> Database
```

---

# AI Integration Rules

## OpenAI

All OpenAI logic must be isolated inside:

```text
services/ai_service.py
integrations/openai_client.py
```

## Structured Outputs

Always prefer structured outputs.

Example:

```json
{
  "intent": "support",
  "confidence": 0.92
}
```

## Prompt Management

Prompts belong in:

```text
utils/prompts.py
```

Avoid inline prompts inside routes.

---

# Telegram Integration

Endpoint:

```http
POST /telegram/webhook
```

Responsibilities:

- receive updates
- validate payloads
- route messages
- send AI responses

Telegram logic must NOT contain:

- business workflows
- SQL logic
- prompt engineering

---

# Workflow Automation

Use n8n for:

- support task creation
- notifications
- summaries
- integrations

n8n communication:

- webhook-based
- async HTTP calls

Workflow triggers must:

- be logged
- be retryable
- handle failures gracefully

---

# Logging Standards

Mandatory logging:

- AI requests
- webhook requests
- workflow triggers
- external API failures
- retries
- exceptions

Use structured logging.

Avoid:

- print()
- silent exception swallowing

---

# Error Handling

Use centralized exception handlers.

Every external call must:

- use timeout
- handle retries
- catch known exceptions

Never expose internal stack traces to clients.

---

# API Design

## REST Standards

Use RESTful naming.

Correct:

```http
GET /api/chats
GET /api/messages
POST /api/ai/process
```

Avoid:

```http
GET /getAllChats
POST /processMessageNow
```

## Response Models

Always define:

- response_model
- status_code
- descriptions

---

# Security

## Environment Variables

All secrets must come from `.env`.

Required:

```env
DATABASE_URL=
OPENAI_API_KEY=
TELEGRAM_BOT_TOKEN=
N8N_WEBHOOK_URL=
```

Never hardcode:

- API keys
- tokens
- secrets

---

# Rate Limiting

Implement:

- anti-spam
- per-user limits
- webhook protection

Suggested:

- slowapi
- Redis-based throttling

---

# Background Jobs

## Use BackgroundTasks Only For

Safe fire-and-forget:

- logging
- lightweight notifications

## Use Queue System For

Heavy tasks:

- summaries
- document processing
- retries
- scheduled jobs

Preferred:

- Celery
- RQ

---

# Docker Requirements

Containers:

- backend
- postgres
- n8n

Optional:

- redis

Project must fully run via:

```bash
docker-compose up
```

---

# Testing Rules

Use:

- pytest
- httpx AsyncClient
- async integration tests

Avoid:

- sync test clients
- monkeypatching internals

Use dependency overrides.

---

# Linting & Formatting

Mandatory:

- type hints
- Ruff
- black formatting
- import sorting

Commands:

```bash
ruff check --fix .
ruff format .
```

---

# Documentation Standards

README must include:

- project overview
- architecture diagram
- setup instructions
- environment variables
- API examples
- screenshots

Swagger docs:

- autogenerated
- documented endpoints
- response schemas

---

# Performance Guidelines

Prefer:

- async I/O
- SQL-first aggregation
- DB-side filtering

Avoid:

- unnecessary Python loops
- N+1 queries
- blocking operations

---

# Production Standards

Project must be:

- GitHub-ready
- Dockerized
- scalable
- modular
- observable
- portfolio-quality

Code should demonstrate:

- backend engineering
- AI integration
- workflow automation
- production architecture

---

# Anti-Patterns (Forbidden)

Do NOT:

- put business logic in routes
- use sync DB drivers
- use blocking code in async routes
- duplicate validation logic
- hardcode secrets
- swallow exceptions
- use giant service classes
- tightly couple modules
- call OpenAI directly from routers
- bypass repositories

---

# Development Roadmap

## Phase 1

- FastAPI setup
- PostgreSQL
- Alembic
- Docker

## Phase 2

- Models
- Repositories
- DB layer

## Phase 3

- Telegram integration
- Webhooks

## Phase 4

- OpenAI integration
- Structured outputs

## Phase 5

- Intent classification
- AI routing

## Phase 6

- n8n workflows

## Phase 7

- Logging
- Error handling
- Retry logic

## Phase 8

- Deployment
- Containerization

---

# Final Goal

Build a production-style AI automation platform suitable for:

- portfolio showcase
- backend engineering interviews
- AI automation roles
- real-world extensibility
- scalable integrations
