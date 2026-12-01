<p align="center">
  <img src="docs/readme/cortex-archivist.webp" alt="Cortex Lab Archivist Mascot" width="210" />
</p>

<h1 align="center">Cortex Lab</h1>

<p align="center">
  <strong>Personal AI Second Brain — Persistent Memory, Hybrid Agentic RAG &amp; Multimodal Reasoning</strong>
</p>

<p align="center">
  <a href="#-architecture"><img src="https://img.shields.io/badge/Architecture-Agentic%20RAG%20%2B%20Graph-6D5BD0?style=for-the-badge" alt="Architecture" /></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/Backend-FastAPI%20%2B%20Python%203.11-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" /></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/Web-Next.js%2015%20%2B%20React%2019-111827?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 15" /></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/Mobile-Expo%2054%20%2B%20React%20Native-4630EB?style=for-the-badge&logo=expo&logoColor=white" alt="Expo" /></a>
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Deploy-Local%20GPU%20%7C%20Render%20Cloud-2563EB?style=for-the-badge" alt="Deployment" /></a>
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-project-structure">Structure</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-documentation">Documentation</a>
</p>

---

## Overview

**Cortex Lab** is a full-stack personal AI workspace that ingests your conversations, documents, and ambient voice notes, organizes them into a persistent multi-representation memory store, and reasons over them with multi-agent retrieval and self-reflective verification.

Unlike stateless chat interfaces, Cortex Lab tracks **how your knowledge and beliefs evolve over time**, fuses multiple retrieval channels in parallel, and traces exactly how retrieved memories inform every answer—across **Web**, **Mobile**, and **Ambient Voice** clients.

---

## ✨ Features

| Capability | What It Does |
| :--- | :--- |
| 🧠 **Persistent Multi-Tier Memory** | Stores memories across **FAISS** hot/warm/cold vector tiers, **DuckDB** structured metadata, and a **NetworkX** entity-relationship knowledge graph. |
| 🔍 **Multi-Channel Hybrid Retrieval** | Combines dense semantic vectors, sparse lexical search, knowledge graph traversal, temporal SQL queries, atomic propositions, and **PageIndex** document reasoning with Cross-Encoder reranking. |
| 🤖 **Agentic Orchestration & Routing** | Routes queries across specialized agents (Timeline, Causal, Reflection, Planning, Arbitration) with adaptive complexity tiers and autonomous execution loops. |
| 🪞 **Self-Reflective Verification** | Applies **Self-RAG**, **CRAG**, and **FLARE**-style corrective checks alongside live pipeline trace visualization and observability dashboards. |
| 🎙️ **Ambient Voice & Speaker ID** | Supports hands-free wake-word detection (`openwakeword`), VAD (`webrtcvad`), local transcription (`faster-whisper`), speaker enrollment (`resemblyzer`), and neural TTS (`piper-tts`). |
| 📱 **Web & Mobile Clients** | Ships a **Next.js 15 + Tailwind CSS** dashboard (chat, memory browser, knowledge graph, documents, live pipeline trace) and an **Expo / React Native** mobile app. |
| ☁️ **Local GPU or Cloud Runtime** | Run locally with quantized **Qwen / DeepSeek** models (`torch` + `transformers` + `bitsandbytes`) or deploy in cloud mode (`SKIP_LOCAL_MODEL=true`) powered by **Gemini** + **Supabase / Google Drive** backups. |

---

## 🏗️ Architecture

### High-Level Platform Topology

```mermaid
flowchart TB
    subgraph Clients["Client Surfaces"]
        Web["Web App (Next.js 15 + Zustand)"]
        Mob["Mobile App (Expo 54 + React Native)"]
        Amb["Ambient Audio (Whisper + Resemblyzer + Piper)"]
    end

    subgraph API["FastAPI Gateway (backend/server.py)"]
        Rest["REST + SSE Streaming"]
        WS["WebSocket Live Audio"]
        Auth["Auth & Cloud Backup (Google Drive / Supabase)"]
    end

    subgraph Core["CortexRAGEngine (backend/src/engine.py)"]
        Query["Query Intelligence (Analyzer + Transformer)"]
        Agents["Agent Orchestrator & Tier Router"]
        Ret["Hybrid Retriever + Cross-Encoder Reranker"]
        Ingest["Memory Ingestion & Belief Evolution"]
        Cache["Multi-Level Cache"]
    end

    subgraph Stores["Memory & Reasoning Backends"]
        FAISS["FAISS Vector Tiers"]
        Duck["DuckDB Metadata Store"]
        Graph["NetworkX Knowledge Graph"]
        Wiki["Wiki & PageIndex Layer"]
        LLM["LLM Provider (Local Quantized Model / Gemini API)"]
    end

    Web --> Rest
    Mob --> Rest
    Amb --> WS
    Rest --> Core
    WS --> Core
    Auth --> Core

    Query --> Agents
    Agents --> Ret
    Ret --> Cache
    Ret --> FAISS
    Ret --> Duck
    Ret --> Graph
    Ret --> Wiki
    Agents --> LLM
    Ingest --> FAISS
    Ingest --> Duck
    Ingest --> Graph
```

### Query & Memory Reasoning Flow

```mermaid
flowchart LR
    Q["User Query / Voice"] --> A["Query Analyzer & Complexity Router"]
    A --> B["Query Transform (Multi-Query / HyDE / Step-Back)"]
    B --> C["Parallel Hybrid Retrieval (Vector + Graph + Temporal + Wiki)"]
    C --> D["RRF Fusion & Cross-Encoder Reranking"]
    D --> E["Specialized Agent Orchestration"]
    E --> F["Self-RAG / CRAG Verification"]
    F --> G["Streamed Answer + Pipeline Trace"]
    G --> H["Async Memory Consolidation & Belief Update"]
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | Python 3.11, FastAPI, Uvicorn, Pydantic v2, WebSockets, SSE |
| **AI & Retrieval** | PyTorch, Transformers, PEFT, BitsAndBytes, Sentence-Transformers, FAISS, DuckDB, NetworkX, PageIndex, Google GenAI SDK |
| **Voice & Ambient** | `faster-whisper`, `resemblyzer`, `piper-tts`, `webrtcvad`, `openwakeword`, `onnxruntime`, `sounddevice` |
| **Web Frontend** | Next.js 15, React 19, TypeScript, Tailwind CSS, Framer Motion, Zustand, React Markdown, KaTeX, Playwright |
| **Mobile Client** | Expo ~54, React Native 0.81, Expo Audio / SecureStore / FileSystem, AsyncStorage, React Native SVG |
| **Cloud & Ops** | Render (`render.yaml`), Supabase (`psycopg`), Google Drive OAuth Backups |

---

## 📂 Project Structure

```text
Cortex-Lab/
├── backend/                  # FastAPI server, RAG engine, agents, retrieval & storage
│   ├── server.py             # Main API entry point (REST, SSE streaming, WebSockets)
│   ├── requirements.txt      # Full local + voice + ML runtime dependencies
│   ├── requirements.render.txt # Lightweight cloud deployment dependencies
│   └── src/
│       ├── engine.py         # Central CortexRAGEngine coordinator
│       ├── agents/           # Orchestrator, specialized agents, tier router, extensions
│       ├── retrieval/        # Hybrid retriever, query engine, wiki planner
│       ├── storage/          # FAISS vector store, DuckDB metadata, NetworkX graph
│       ├── ingestion/        # Memory ingestion & processing pipelines
│       ├── ambient/          # Ambient listening, VAD, transcription & speaker ID
│       ├── auth/ & cloud_backup/ # OAuth gates, Google Drive & Supabase backup sync
│       └── cache/, llm/, models/, runtime/, wiki/
├── frontend/                 # Next.js 15 web application
│   └── src/
│       ├── app/              # App Router entry points & global styling
│       ├── components/       # Chat, KnowledgeGraph, MemoryBrowser, Observability, Voice
│       └── lib/              # API clients & state helpers
├── mobile/                   # Expo / React Native mobile app (Android & iOS)
│   └── src/                  # Screens, modals, providers, theme & shared modules
├── scripts/                  # Dataset generation, fine-tuning, ingestion & live tests
├── docs/                     # Deployment runbooks, auth backup setup, ADRs & readme visuals
├── shared/                   # Shared definitions across clients
├── infra/                    # Infrastructure configuration
├── render.yaml               # Render blueprint for cortex-backend & cortex-frontend
├── start.ps1 / start.sh      # One-command local dev launchers (Windows & Linux/macOS)
└── USAGE_GUIDE.sh            # Command reference for training, testing & server startup
```

---

## 🚀 Quick Start

### Option 1: One-Command Local Launch

**Windows (PowerShell):**
```powershell
.\start.ps1
```

**Linux / macOS:**
```bash
chmod +x start.sh
./start.sh
```

> `start.ps1` automatically detects whether PyTorch is available; if not, it switches to `SKIP_LOCAL_MODEL=true` (Gemini cloud fallback mode) and starts both the FastAPI backend (`http://localhost:8000`) and Next.js frontend (`http://localhost:3000`).

---

### Option 2: Manual Setup (Backend, Web & Mobile)

<details>
<summary><strong>1. Backend API (FastAPI)</strong></summary>

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1        # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt   # Or requirements.render.txt for lightweight cloud mode

# Configure environment variables (see backend/.env.example)
python server.py
```
Backend runs at `http://localhost:8000` (health check: `GET /api/health`).

</details>

<details>
<summary><strong>2. Web Frontend (Next.js 15)</strong></summary>

```powershell
cd frontend
npm install
npm run dev
```
Web UI runs at `http://localhost:3000`. Run end-to-end tests with `npm run e2e`.

</details>

<details>
<summary><strong>3. Mobile App (Expo)</strong></summary>

```powershell
cd mobile
npm install
npm run start
```
Use `npm run android`, `npm run ios`, or `npm run build:apk` (EAS) for native builds.

</details>

---

### Option 3: Cloud Deployment (Render)

Cortex Lab includes a ready-to-use [`render.yaml`](render.yaml) blueprint defining both `cortex-backend` (`SKIP_LOCAL_MODEL=true`) and `cortex-frontend`. See [Render Deployment Guide](docs/render-deployment.md) and [Auth & Backup Setup](docs/auth-backup-setup.md) for environment variable configuration (`GOOGLE_API_KEY`, `CORTEX_AUTH_SECRET`, `SUPABASE_*`, Google OAuth).

---

## 📖 Documentation

| Guide | Description |
| :--- | :--- |
| [Vision-Plan.md](Vision-Plan.md) | Core vision, memory ingestion lifecycle, and implementation roadmap |
| [Agentic-RAG-Architecture.md](Agentic-RAG-Architecture.md) | Retrieval tiers, wiki layer, and escalation design |
| [RAG-Architecture.md](RAG-Architecture.md) | Comprehensive reference of retrieval, reranking, and self-reflection techniques |
| [Agent-2.0.md](Agent-2.0.md) | Next-gen agent runtime, extensions, and autonomous loop specifications |
| [Orchestrator.md](Orchestrator.md) | Multi-agent routing and orchestration details |
| [Fine-Tuning.md](Fine-Tuning.md) | Training and fine-tuning pipeline (`train_model.py`, `scripts/fine_tune_cortex.py`) |
| [docs/render-deployment.md](docs/render-deployment.md) | Cloud deployment walkthrough for Render |
| [docs/auth-backup-setup.md](docs/auth-backup-setup.md) | Google Drive & Supabase backup authentication setup |

---

## 👤 Attribution

Originally created by [Suraj Kumar](https://github.com/Suraj-creation).
