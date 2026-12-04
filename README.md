# InsightLoop — AI-Powered Feedback Intelligence Platform

InsightLoop is a multi-tenant, AI-powered customer feedback intelligence platform built as a B.Tech Minor Project. It enables businesses to create dynamic QR-based feedback forms, automatically analyze every response with a LangGraph + Google Gemini NLP pipeline, monitor real-time sentiment and high-urgency alerts on a dashboard, and chat with their feedback data using Retrieval-Augmented Generation (RAG) with source citations.

---

## Architecture Overview

InsightLoop is split into three decoupled services backed by a hybrid relational + document + vector database layer:

```text
┌───────────────────────────┐
│   Frontend (Vercel)       │  HTML5, CSS3, Vanilla JS, Bootstrap 5, Chart.js
│   - Business Dashboard    │
│   - Public QR Form        │
└─────────────┬─────────────┘
              │ HTTPS (REST + SSE)
              ▼
┌───────────────────────────┐       ┌──────────────────────────────────┐
│   Backend (Node.js)       │──────▶│ MySQL (AlwaysData)               │
│   Express.js (Port 5000)  │       │ businesses, forms, questions,    │
│   - JWT Auth & Forms CRUD │       │ qr_codes, alerts, admins         │
│   - Analytics Aggregation │       └──────────────────────────────────┘
│   - SSE Chat Proxy        │──────▶┌──────────────────────────────────┐
└─────────────┬─────────────┘       │ MongoDB Atlas                    │
              │ HTTP +              │ responses (answers + ai_analysis)│
              │ X-Internal-Secret   │ chat_threads (messages, summary) │
              ▼                     └──────────────────────────────────┘
┌───────────────────────────┐                      ▲
│   AI Service (Python)     │──────────────────────┘
│   FastAPI + LangGraph     │──────▶┌──────────────────────────────────┐
│   (Port 8000)             │       │ Vector Store                     │
│   - 4-Node Analysis Graph │       │ ChromaDB (dev) / Qdrant (prod)   │
│   - RAG Streaming Chat    │       └──────────────────────────────────┘
│   - Urgency Alert Checker │──────▶ Google Gemini API + LangSmith
└───────────────────────────┘
```

### Key Design Principles
- **Strict Service Isolation:** The frontend only communicates with the Node.js backend. The FastAPI AI service is internal-only and protected by an `X-Internal-Secret` header on all routes except `/health`.
- **Hybrid Persistence:** Structured relational entities (businesses, forms, questions, QR codes, alerts) live in **MySQL**, while flexible feedback answers, AI analysis payloads, and chat threads live in **MongoDB**.
- **Non-Blocking Feedback Ingestion:** Customer form submissions save immediately to MongoDB and trigger the AI pipeline asynchronously (with a retry worker for resilience).
- **Multi-Tenant Vector Search:** Feedback summaries and prose embeddings are stored in **Qdrant Cloud** (or **ChromaDB** locally) and filtered strictly by `business_id` and `form_id`.

---

## Core Features

1. **Dynamic Form Builder & QR Feedback Collection**
   - Business owners create custom forms with rating, yes/no, and open-text questions.
   - Generates client-side QR codes linking to a public, login-free `feedback.html` form.

2. **LangGraph Feedback Analysis Pipeline (`ai-service`)**
   - **`analyze_text_node`**: Single-call Gemini NLP extraction across all text answers (sentiment, score, topics, key phrases, intent, emotions).
   - **`derive_overall_node`**: Deterministic rule-based aggregation for overall sentiment, complaint flag, dominant topic, and urgency (`low` / `medium` / `high`).
   - **`summarize_node`**: Generates a concise 1–2 sentence human-readable summary.
   - **`embed_store_node`**: Converts the response into natural-language prose, embeds it with `text-embedding-004`, stores it in Qdrant/ChromaDB, and `$set`s `ai_analysis` in MongoDB.

3. **Real-Time Analytics & Urgency Alerts**
   - Dashboard and analysis views powered by MongoDB aggregation pipelines and Chart.js (sentiment trends, topic breakdowns, CSAT, and rating distributions).
   - Automatic MySQL alert creation when high-urgency responses cross the configured threshold within the alert window.

4. **RAG Chat with Interactive Source Citations**
   - One persistent chat thread per `(business_id, form_id)` stored in MongoDB, with a sliding context window (last 20 messages) and lazy summarization.
   - Pre-LLM input sanitization and prompt-injection guardrails (`guardrails.py`).
   - LangGraph tool-calling agent (`search_feedback`) performs filtered semantic search in Qdrant/ChromaDB and streams tokens over Server-Sent Events (SSE).
   - Frontend citation chips support hover-to-peek and click-to-pin modals that lazy-load full response details via `GET /api/responses/:id`.

---

## Repository Structure

```text
InsightLoop/
├── ai-service/                     # Python FastAPI + LangGraph AI microservice
│   ├── app/
│   │   ├── main.py                 # FastAPI app, CORS, X-Internal-Secret middleware, lifespan
│   │   ├── config.py               # Pydantic Settings (.env)
│   │   ├── routes/                 # /health, /analyze, /chat/*, /summary
│   │   ├── pipeline/               # 4-node LangGraph feedback analysis pipeline
│   │   ├── chat/                   # Streaming RAG chat graph, guardrails, context manager
│   │   ├── vector/                 # ChromaDB / Qdrant wrapper + Gemini embedder
│   │   ├── db/                     # Async Motor (MongoDB) & aiomysql (MySQL) clients
│   │   ├── alerts/                 # High-urgency threshold checker
│   │   └── workers/                # Retry worker for pending/failed responses
│   ├── docs/                       # AI service architecture & debugging docs
│   ├── requirements.txt
│   └── .env.example
│
├── backend/                        # Node.js + Express REST API & SSE proxy
│   ├── src/
│   │   ├── app.js                  # Express app entry point (Port 5000)
│   │   ├── config/                 # MySQL (mysql2) & MongoDB (Mongoose) connections
│   │   ├── controllers/            # Auth, forms, responses, analytics, chat, alerts, QR, admin
│   │   ├── middleware/             # JWT auth, admin auth, global error handler
│   │   ├── models/                 # MySQL & Mongoose schemas
│   │   └── routes/                 # /api/* route definitions
│   ├── BACKEND_DOCUMENTATION.md
│   └── package.json
│
├── frontend/                       # Vanilla HTML/CSS/JS frontend (Vercel)
│   ├── index.html                  # Public landing page (GSAP animations)
│   ├── feedback.html               # Public QR feedback submission page
│   ├── pages/                      # login, register, dashboard, forms, responses, analysis, chat, settings
│   ├── components/                 # Shared navbar & sidebar
│   ├── css/                        # Modular stylesheets
│   ├── js/                         # Modular ES scripts & central apiFetch wrapper
│   └── docs/                       # Frontend documentation & API guides
│
├── InsightLoop_Database_Design.md  # Full MySQL + MongoDB schema design
├── frontend-api-docs.md            # Frontend-Backend API contract
└── README.md                       # Project overview (this file)
```

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | HTML5, CSS3, Vanilla JS (ES Modules), Bootstrap 5.3, Chart.js 4.4, GSAP 3.12, QRCode.js, Marked.js, DOMPurify |
| **Backend** | Node.js, Express 4.18, Mongoose 7.5, `mysql2`, JWT (`jsonwebtoken`), `bcryptjs`, Helmet, Axios, `express-rate-limit` |
| **AI Service** | Python 3.10+, FastAPI 0.115, Uvicorn, LangChain 0.3, LangGraph 0.2, `langchain-google-genai`, Gemini LLM & `text-embedding-004`, Motor, `aiomysql`, Tenacity, APScheduler, LangSmith |
| **Databases** | MySQL (AlwaysData), MongoDB Atlas, Qdrant Cloud (production) / ChromaDB (local dev) |
| **Hosting** | Vercel (Frontend), Render (Node.js Backend & FastAPI AI Service) |

---

## Local Development Setup

### Prerequisites
- **Node.js** v18+ and npm
- **Python** 3.10+ and `pip`
- **MySQL** instance and **MongoDB** URI (local or Atlas)
- **Google Gemini API Key** (from Google AI Studio)

### 1. Start the AI Service (`ai-service/`)
```bash
cd ai-service
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Fill in GEMINI_API_KEY, INTERNAL_SECRET, MONGO_URI, MYSQL_* in .env
uvicorn app.main:app --reload --port 8000
```
Interactive API docs will be available at `http://localhost:8000/docs`.

### 2. Start the Node.js Backend (`backend/`)
```bash
cd backend
npm install
# Create a .env file with PORT=5000, MySQL/MongoDB credentials, JWT_SECRET,
# AI_SERVICE_URL=http://localhost:8000, and matching INTERNAL_SECRET
npm run dev
```
Health check: `GET http://localhost:5000/api/health`.

### 3. Run the Frontend (`frontend/`)
Since the frontend uses ES modules (`type="module"`), serve the `frontend/` directory over HTTP (e.g., VS Code Live Server or `npx serve frontend`).
- Update `API_BASE` in `frontend/js/config.js` to `http://localhost:5000` when testing against a local backend.

---

## Deployment Architecture

| Component | Platform | Notes |
|---|---|---|
| **Frontend** | Vercel | Static hosting; connects to Render backend via `API_BASE` |
| **Backend** | Render (Web Service) | Runs Express API + SSE proxy (`X-Accel-Buffering: no`) |
| **AI Service** | Render (Web Service) | Runs Uvicorn + FastAPI with `VECTOR_STORE_BACKEND=qdrant` |
| **Databases** | MongoDB Atlas, AlwaysData MySQL, Qdrant Cloud | Shared by backend & AI service |

---

## Detailed Component Documentation

- **Database Design:** [InsightLoop_Database_Design.md](./InsightLoop_Database_Design.md)
- **AI Service:** [ai-service/docs/AI_Service_Documentation.md](./ai-service/docs/AI_Service_Documentation.md) & [ai-service/docs/chat_rag_debug.md](./ai-service/docs/chat_rag_debug.md)
- **Backend:** [backend/BACKEND_DOCUMENTATION.md](./backend/BACKEND_DOCUMENTATION.md)
- **Frontend:** [frontend/docs/Frontend_Documentation.md](./frontend/docs/Frontend_Documentation.md)
