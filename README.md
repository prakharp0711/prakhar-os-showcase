# PrakharOS

**Local-first personal AI command center for Windows 11 (8 GB RAM) & Android Termux**

> **Public showcase repository** — This repository is published strictly as a portfolio showcase. The core application source code (`backend/`, `frontend/src/`, scripts, and database files) is kept in a **private repository** and is **not** included here. Only documentation, license, and screenshot placeholders are published.

## The Problem

Working with multiple AI models — Gemini, ChatGPT, Grok, Claude, and Groq — usually means juggling separate chats, tabs, and logins. Every new conversation starts from scratch: your project state, files, and decisions don't carry over. PrakharOS solves this by unifying context across models and sessions in one local-first command center, so you never lose your place.

## Key Modules

- **AI Hub & Multi-Model Handoff** — Route between Gemini, ChatGPT, Grok, Claude, and Groq from one interface, carrying context forward instead of starting over.
- **Shared AI Brain** — A persistent shared memory layer so models and sessions build on the same project context.
- **Knowledge Library with SQLite FTS5** — Full-text search over your personal knowledge base, stored locally in SQLite.
- **Projects** — Organize work by project with associated state and context.
- **Tasks** — Task management tied to your projects and AI conversations.
- **Learning Tracks** — Curated learning paths and progress tracking.
- **Website Directory** — Quick access to your essential tools and resources.
- **Analytics** — Insights into your AI usage and productivity.

## Architecture

```mermaid
graph LR
    Client["Windows 11 / Android Termux (:5173)"]
    Frontend["React + TypeScript + Vite + Tailwind CSS v4"]
    Backend["FastAPI backend (:8001)"]
    SQLite["SQLite FTS5"]
    Brain["Shared AI Brain"]
    Proxy["Free LLM Proxy Router (:8080)"]
    Omni["OmniDiscover (:8002)"]

    Client <--> Frontend
    Frontend <--> Backend
    Backend <--> SQLite
    Backend <--> Brain
    Backend <--> Proxy
    Backend -.-> Omni
```

Data flows: Windows 11 / Android Termux (:5173) ↔ React + TypeScript + Vite + Tailwind CSS v4 frontend ↔ FastAPI backend (:8001) ↔ SQLite FTS5 + Shared AI Brain + Free LLM Proxy Router (:8080), with optional OmniDiscover (:8002).

## Tech Stack

| Layer | Technology |
|-------|------------|
| Client platforms | Windows 11, Android Termux (ARM64) |
| Frontend | React + TypeScript + Vite + Tailwind CSS v4 |
| Backend | FastAPI (Python) |
| Database / Search | SQLite with FTS5 full-text search |
| AI routing | Free LLM Proxy Router (:8080) |
| Optional discovery | OmniDiscover (:8002) |

## Engineering Highlights

- **Low-resource design** — Built to run comfortably on 8 GB RAM machines.
- **ARM64 Termux compatible** — Runs on Android via Termux.
- **Privacy-first local SQLite** — Your data stays on your device; nothing leaves unless you choose to route through a model provider.
- **Local-first** — Core features work offline; project state persists locally.

## Author

**Prakhar Prajapati** — B.Tech CSE Student at Acropolis Institute of Technology and Research (AITR), Indore, India  
GitHub: https://github.com/prakharp0711

## License

All Rights Reserved. See [LICENSE](LICENSE).