# Generic AI Chatbot API Orchestrator – Architecture Document

## 1. Overview

This system is a **generic AI-powered chatbot platform** that allows companies to integrate their own APIs and interact with them via natural language.

Instead of hardcoding logic, the system dynamically:

* Understands user intent using LLM
* Maps intent to registered APIs
* Executes APIs via a generic orchestration layer
* Returns structured responses

---

## 2. High-Level Architecture

```
User → Chat UI → FastAPI Backend → LLM (LangGraph Agent)
                                      ↓
                          Tool Selection Layer
                          ↓                ↓
                Internal Tools      Dynamic API Tools
                          ↓                ↓
                     Executor Layer (Generic API Caller)
                                      ↓
                               Company APIs
```

---

## 3. Tech Stack

### Backend

* **Python (FastAPI)** → API layer
* **LangChain / LangGraph** → Agent orchestration
* **Pydantic** → Schema validation
* **SQLAlchemy / Prisma (optional)** → ORM

### AI Layer

* OpenAI / Claude / Azure OpenAI → LLM
* LangGraph → stateful agent (recommended over raw ReAct)

### Database

* **PostgreSQL** (recommended)
* Redis → caching / session memory

### Infra (later stage)

* Docker
* Kubernetes (optional)
* Nginx

---

## 4. Core Components

### 4.1 Chat API (FastAPI)

Handles:

* User messages
* Session management
* Calls agent

---

### 4.2 Agent Layer (LangGraph)

Responsible for:

* Intent understanding
* Tool selection
* Multi-step reasoning

Types of tools:

1. Internal Tools (Python functions)
2. Dynamic Tools (Company APIs)

---

### 4.3 Tool System

#### A. Internal Tools

* detect_stage
* extract_lead_info
* memory tools

#### B. Dynamic Tools (IMPORTANT)

Generated from DB:

* Each API → converted into tool metadata
* Uses generic executor

---

### 4.4 Generic API Executor

Single function to call all external APIs:

```python
def call_company_api(api_id: str, params: dict):
    api = get_api_config(api_id)

    response = requests.request(
        method=api.method,
        url=api.url,
        headers=api.headers,
        json=params
    )

    return response.json()
```

---

### 4.5 API Registry System

Companies register APIs via dashboard or API.

---

## 5. Database Design

### 5.1 Companies Table

| Field      | Type      |
| ---------- | --------- |
| id         | UUID      |
| name       | string    |
| api_key    | string    |
| created_at | timestamp |

---

### 5.2 APIs Table

| Field       | Type              |
| ----------- | ----------------- |
| id          | UUID              |
| company_id  | FK                |
| name        | string            |
| description | text              |
| endpoint    | string            |
| method      | string (GET/POST) |
| headers     | JSON              |
| auth_type   | string            |
| created_at  | timestamp         |

---

### 5.3 API Schemas Table

| Field         | Type |
| ------------- | ---- |
| id            | UUID |
| api_id        | FK   |
| input_schema  | JSON |
| output_schema | JSON |

---

### 5.4 Conversations Table

| Field      | Type      |
| ---------- | --------- |
| id         | UUID      |
| company_id | FK        |
| user_id    | string    |
| created_at | timestamp |

---

### 5.5 Messages Table

| Field           | Type           |
| --------------- | -------------- |
| id              | UUID           |
| conversation_id | FK             |
| role            | user/assistant |
| content         | text           |
| created_at      | timestamp      |

---

## 6. Flow of Execution

### Step 1: User Input

User sends message:

```
"Show my last 5 orders"
```

---

### Step 2: Agent Processing

* LLM understands intent
* Finds matching tool (API)

---

### Step 3: Tool Selection

Agent selects:

```
get_user_orders
```

---

### Step 4: Tool Execution

Generic executor calls:

```
POST /orders
{
  "user_id": "123"
}
```

---

### Step 5: Response Formatting

* Raw API response → cleaned
* Returned to user

---

## 7. Dynamic Tool Generation

When loading agent:

```python
tools = []

for api in db_apis:
    tools.append(
        Tool(
            name=api.name,
            func=call_company_api,
            description=generate_tool_description(api)
        )
    )
```

---

## 8. Tool Description Strategy (CRITICAL)

Since companies don’t write docstrings:

You must enforce:

| Field        | Required |
| ------------ | -------- |
| name         | ✅        |
| description  | ✅        |
| input fields | ✅        |
| example      | ✅        |

Then convert → LLM-friendly format.

---

## 9. Memory & State

Use:

* Redis → short-term memory
* DB → long-term conversation

LangGraph helps manage:

* conversation state
* tool outputs
* retries

---

## 10. Security

* API key per company
* Rate limiting
* Input validation
* API call logging

---

## 11. Future Enhancements

* UI dashboard for API registration
* API testing playground
* Analytics (tool usage, failures)
* Multi-step workflows (LangGraph chains)
* Fine-tuned intent routing

---

## 12. Key Design Principles

* ❌ No hardcoded business logic
* ✅ Everything driven by metadata
* ✅ Single generic executor
* ✅ LLM decides, system executes

---

## 13. Summary

This system acts as:

👉 "AI Layer on top of Company APIs"

* Companies plug APIs
* Your system provides intelligence
* Chatbot becomes universal interface

---
