# Simple Webhook Delivery Tracker

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Code Style: Black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![Tests](https://img.shields.io/badge/tests-passing-brightgreen.svg)](tests/)

**Simple Webhook Delivery Tracker** is an operational web application and API engine engineered to capture, inspect, validate, and replay incoming and outgoing HTTP webhook events. Designed for high-visibility debugging, it acts as a transparent proxy and inspection layer between external event sources (e.g., Stripe, GitHub, Shopify) and your internal microservices.

---

## 📋 Table of Contents

- [Problem Statement \& Target Audience](#-problem-statement--target-audience)
- [Key Features](#-key-features)
- [Architecture \& System Design](#-architecture--system-design)
- [Technology Stack](#-technology-stack)
- [Installation \& Setup](#-installation--setup)
- [Environment Variables Configuration](#-environment-variables-configuration)
- [Usage Guide](#-usage-guide)
  - [Starting the Application](#starting-the-application)
  - [API Endpoints Overview](#api-endpoints-overview)
  - [Example Workflow](#example-workflow)
- [Automated Testing](#-automated-testing)
- [Project Structure](#-project-structure)
- [Roadmap / Future Enhancements](#-roadmap--future-enhancements)
- [License](#-license)

---

## 🎯 Problem Statement & Target Audience

### The Problem
Third-party webhooks are inherently asynchronous and fragile. In production environments, webhooks routinely fail due to:
* **Silent drops & network transients:** Downstream endpoints return intermittent `5xx` errors or time out without alert systems catching the loss.
* **Payload schema changes:** Unannounced vendor API updates break request parsing in receiver services.
* **Signature verification failures:** Mismatched secrets, incorrect raw-body encoding, or header formatting nuances cause hidden `401 Unauthorized` responses.
* **Lack of replay mechanisms:** Retrying failed webhooks requires manually triggering upstream events or crafting ad-hoc `curl` scripts.

### Target Audience
* **Backend & Systems Engineers** building or maintaining integrations with external platforms.
* **Integration Engineers & QA Specialists** simulating edge-case webhook payloads and status responses.
* **DevOps Teams** requiring clear auditing and latency metrics for third-party traffic entering local or cloud networks.

---

## 🚀 Key Features

* **Dynamic Ingestion Endpoint Generator:** Generate isolated ingestion routes on the fly. Each endpoint captures raw HTTP request payloads, query parameters, custom/standard headers, source IP addresses, and exact nanosecond timestamps.
* **Real-time Inspection Dashboard:** Built using React, TypeScript, and TailwindCSS, providing visual payload exploration, JSON syntax highlighting, header diffing, and filterable event streams by HTTP status code, endpoint, or provider.
* **Configurable Replay Engine:** Re-send captured webhook events to any local or remote target destination with an async `httpx` engine. Supports real-time payload modification, header injection, and override routing.
* **HMAC Signature Validation Editor:** Define and test HMAC validation rules dynamically for major providers (Stripe, GitHub, Shopify, Twilio, Slack) against pre-configured shared secrets before processing payloads downstream.

---

## 🏗️ Architecture & System Design

The application uses an asynchronous single-process architecture powered by FastAPI and Uvicorn, storing structured events in SQLite for fast low-latency persistence.

```
                   +-------------------------------------------------+
                   |           Third-Party Event Sources             |
                   |       (Stripe, GitHub, Shopify, Custom)         |
                   +-----------------------+-------------------------+
                                           |
                                           | HTTP POST (Webhook Payload)
                                           v
+-----------------------------------------------------------------------------------+
|                   Simple Webhook Delivery Tracker Core Host                       |
|                                                                                   |
|  +---------------------------+       +-----------------------------------------+  |
|  | Dynamic Ingestion Engine  | ----> | HMAC Signature Verification Engine     |  |
|  | (`/api/v1/ingest/{id}`)   |       | (`src/core.py` - HMAC SHA256/SHA1)      |  |
|  +-------------+-------------+       +--------------------+--------------------+  |
|                |                                          |                       |
|                v                                          v                       |
|  +-----------------------------------------------------------------------------+  |
|  | Async SQLite Persistence Layer (`src/core.py` & `src/models.py`)            |  |
|  +-------------------------------------+---------------------------------------+  |
|                                        |                                          |
|                                        v                                          |
|  +-----------------------------------------------------------------------------+  |
|  | FastAPI Router & Web UI Services (`src/api.py`, React UI)                   |  |
|  +-------------------------------------+---------------------------------------+  |
|                                        |                                          |
|                                        v                                          |
|  +-----------------------------------------------------------------------------+  |
|  | Async HTTP Replay Engine (`httpx` Client)                                   |  |
|  +-------------------------------------+---------------------------------------+  |
|                                        |                                          |
+----------------------------------------|------------------------------------------+
                                         |
                                         | Replayed HTTP POST (Modified / Original)
                                         v
                   +-------------------------------------------------+
                   |            Target Backend Service               |
                   |          (http://localhost:8000/app)            |
                   +-------------------------------------------------+
```

### Module Responsibilities

* **`src/models.py`**: Declares domain schemas using Pydantic, including `WebhookEvent`, `SignatureRule`, `ReplayRequest`, `EndpointConfig`, and output response formats.
* **`src/core.py`**: Encapsulates core service components:
  * Persistent storage interaction layer using SQLite.
  * Extensible HMAC signature computation module.
  * Asynchronous HTTP dispatch layer built on `httpx.AsyncClient`.
* **`src/api.py`**: Implements REST routing, payload ingestion pipelines, event query/filtering parameters, dynamic HMAC rule configurations, and frontend assets delivery.
* **`src/main.py`**: Initializes the FastAPI application context, executes database migrations/table creation, configures CORS middleware, mounts static assets, and exposes the Uvicorn runtime entry point.

---

## 🛠️ Technology Stack

* **Backend Framework:** FastAPI (Python 3.10+)
* **ASGI Server:** Uvicorn
* **Data Validation & Serialization:** Pydantic v2
* **HTTP Client:** `httpx` (Asynchronous)
* **Database Layer:** SQLite3 (via Python `sqlite3` standard library with async-wrapped execution)
* **Frontend UI:** React, TypeScript, TailwindCSS (Bundled/Static target)
* **Test Automation:** Pytest, `httpx` Async Test Client

---

## 📦 Installation & Setup

### Prerequisites
* Python 3.10 or higher
* `pip` and `venv` installed

### 1. Clone & Enter Project Directory
```bash
git clone https://github.com/your-org/simple-webhook-delivery-tracker.git
cd simple-webhook-delivery-tracker
```

### 2. Create and Activate Virtual Environment
```bash
# On Linux/macOS
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## ⚙️ Environment Variables Configuration

Create a `.env` file in the project root based on `.env.example`:

```bash
cp .env.example .env
```

### Available Configuration Options

| Variable Name | Type | Default Value | Description |
| :--- | :--- | :--- | :--- |
| `DATABASE_URL` | `string` | `sqlite:///./webhooks.db` | Path to the local SQLite database file |
| `HOST` | `string` | `127.0.0.1` | Network interface IP address for Uvicorn binding |
| `PORT` | `integer` | `8000` | Network port for running the server |
| `DEBUG` | `boolean` | `true` | Enables verbose logging and interactive OpenAPI docs |
| `CORS_ORIGINS` | `string` | `*` | Comma-separated list of allowed CORS HTTP origins |
| `DEFAULT_SECRET_KEY` | `string` | `change-me-in-production` | Secret used for internal operations and encryption verification |

---

## 💻 Usage Guide

### Starting the Application

Launch the server using Python directly or through Uvicorn:

```bash
# Method 1: Using main entrypoint
python -m src.main

# Method 2: Direct Uvicorn command
uvicorn src.main:app --host 127.0.0.1 --port 8000 --reload
```

Once running, access the services at:
* **Interactive Dashboard (UI):** `http://127.0.0.1:8000/`
* **Swagger API Documentation:** `http://127.0.0.1:8000/docs`
* **ReDoc Documentation:** `http://127.0.0.1:8000/redoc`

---

### API Endpoints Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/endpoints` | Register a new unique dynamic ingestion endpoint ID. |
| `POST` | `/api/v1/ingest/{endpoint_id}` | Catch-all webhook ingestion listener route. |
| `GET` | `/api/v1/events` | Query recorded events with support for status, query parameter, and pagination filters. |
| `GET` | `/api/v1/events/{event_id}` | Retrieve raw payload, computed headers, and latency stats for an event. |
| `POST` | `/api/v1/events/{event_id}/replay` | Replay a captured event payload to a configured target HTTP endpoint. |
| `POST` | `/api/v1/rules` | Register or update an HMAC signature verification rule. |
| `GET` | `/api/v1/rules` | List all active dynamic signature rules. |

---

### Example Workflow

#### 1. Register an Ingestion Endpoint
```bash
curl -X POST "http://127.0.0.1:8000/api/v1/endpoints" \
  -H "Content-Type: application/json" \
  -d '{"name": "Stripe Payment Listener"}'
```
*Output Response:*
```json
{
  "endpoint_id": "ep_8f93a12b",
  "name": "Stripe Payment Listener",
  "url": "http://127.0.0.1:8000/api/v1/ingest/ep_8f93a12b"
}
```

#### 2. Simulate an Incoming Third-Party Webhook
```bash
curl -X POST "http://127.0.0.1:8000/api/v1/ingest/ep_8f93a12b?source=stripe" \
  -H "Content-Type: application/json" \
  -H "X-Stripe-Signature: t=1614000000,v1=9f8a7b..." \
  -d '{"event": "payment_intent.succeeded", "amount": 2500, "currency": "usd"}'
```

#### 3. Replay Event with Modified Payload to Target
```bash
curl -X POST "http://127.0.0.1:8000/api/v1/events/evt_01H1A2B3C4/replay" \
  -H "Content-Type: application/json" \
  -d '{
    "target_url": "http://localhost:5000/webhook-receiver",
    "headers_override": {"X-Custom-Test-Header": "true"},
    "payload_override": {"event": "payment_intent.succeeded", "amount": 5000, "currency": "usd"}
  }'
```

---

## 🧪 Automated Testing

The repository contains an automated test suite using `pytest` and `httpx` to verify endpoint routing, signature validation algorithms, database operations, and async payload delivery replay functions.

### Running Tests

Run the full test suite:
```bash
pytest
```

Run tests with detailed execution details and output logging:
```bash
pytest -v -s
```

Run tests with test coverage summary:
```bash
pytest --cov=src tests/
```

---

## 📁 Project Structure

```
simple-webhook-delivery-tracker/
│
├── .env.example            # Template for environment configuration flags
├── .gitignore              # Standard git exclusion rules
├── requirements.txt        # Production and development dependencies
│
├── src/                    # Source code package
│   ├── __init__.py         # Package initialization
│   ├── models.py           # Pydantic data schemas and response interfaces
│   ├── core.py             # SQLite layer, HMAC validator engine, httpx replay runner
│   ├── api.py              # FastAPI REST endpoints and UI server routing
│   └── main.py             # Server initialization, CORS setup, and Uvicorn entrypoint
│
└── tests/                  # Test suite
    ├── __init__.py         # Test package initialization
    ├── test_core.py        # Core function tests (HMAC, storage logic, async client)
    └── test_api.py         # End-to-end FastAPI endpoint integration tests
```

---

## 🗺️ Roadmap / Future Enhancements

- [ ] **WebSockets / Server-Sent Events (SSE):** Push incoming events to dashboard clients in real time without continuous polling.
- [ ] **Automatic Retry Policies:** Configurable exponential backoff retries for failed replayed webhooks.
- [ ] **Payload Transformation Pipelines:** Pre-replay jq-style payload transformations and field mappings.
- [ ] **Multi-Tenant Authentication:** API Key and OAuth2 bearer token authentication support for hosted multi-user environments.
- [ ] **Cloud Storage Exporters:** Export historical event dumps to AWS S3 or Google Cloud Storage for audit logging.

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.