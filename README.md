<div align="center">
  <a href="https://github.com/adilkhattak42201-del/super-ai-assistant"><img src="banner.svg" alt="Super AI — a full-stack AI chat platform" width="100%" /></a>
</div>

<h1 align="center">SUPER AI</h1>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js%2014-0A0F1E?style=for-the-badge&logo=nextdotjs&logoColor=818CF8" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0A0F1E?style=for-the-badge&logo=fastapi&logoColor=22D3EE" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0A0F1E?style=for-the-badge&logo=typescript&logoColor=818CF8" />
  <img alt="Python" src="https://img.shields.io/badge/Python-0A0F1E?style=for-the-badge&logo=python&logoColor=22D3EE" />
  <img alt="Status" src="https://img.shields.io/badge/Status-Phase%206-0A0F1E?style=for-the-badge&logo=statuspage&logoColor=34D399" />
</p>

<p align="center"><i>A production-quality AI workspace: streaming chat, document RAG, real agent tools, four LLM providers, side-by-side model comparison and a hands-free voice mode.</i></p>

---

## Overview

**Super AI** is a full-stack AI chat platform built around one idea: an assistant should actually *do* the work, not just talk about it. It streams answers word by word, reads your documents before replying, calls real tools, and shows the evidence behind every grounded answer.

The interface is a premium glassmorphism studio in **English, Urdu and Roman Urdu** — with a dashboard that reports real numbers from the database, custom assistants, a prompt library, a model comparison page and a voice mode that listens and speaks back.

This public repository is a **showcase of the product** — screenshots and a demo. The source code is kept private.

---

## Highlights

| Area | What it does |
| --- | --- |
| 💬 **Streaming chat** | Word-by-word answers over Server-Sent Events, markdown and syntax-highlighted code, copy / like / regenerate, stop and keep the partial answer. |
| 📚 **Document RAG** | Upload PDF, TXT, MD and DOCX. Hybrid **BM25 + vector** search (ChromaDB) merged with Reciprocal Rank Fusion, plus an optional cross-encoder re-ranker. |
| 🔎 **Cited answers** | Every grounded reply shows a **Sources** panel with the file, page and exact passage — and says *"not in your documents"* instead of guessing. |
| 🛠️ **Agent tools** | A sandboxed calculator, real date/time, live web search, "search my documents" and long-term memory — each call shown as a **tool card**. |
| 🧠 **Four providers** | **Groq, OpenAI, Google Gemini and Anthropic (Claude)** behind one interface. Only providers with a key appear — no dead options. |
| ⚖️ **Compare mode** | Ask one question and watch up to **4 models** answer side by side in real time. |
| 🎙️ **Voice mode** | Hands-free conversation: speak, hear the answer spoken sentence by sentence as it streams, then it listens again. |
| 📊 **Real dashboard** | Chats, messages, documents, tokens and storage — with a 30-day chart and most-used models. |
| 🧩 **Personalisation** | Custom assistants with their own instructions, model and tools, plus a ready-made prompt library. |

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="screenshots/01-chat.png" alt="Super AI streaming chat" /><br/><sub><b>Streaming chat</b> — real-time answers in English, Urdu and Roman Urdu</sub></td>
    <td width="50%"><img src="screenshots/02-conversation.png" alt="Super AI rich answers" /><br/><sub><b>Rich answers</b> — markdown, code blocks, sources and tool cards</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/03-launcher.png" alt="Super AI launcher" /><br/><sub><b>Launcher</b> — one-click startup for the full workspace</sub></td>
    <td width="50%"><img src="screenshots/04-landing-page.png" alt="Super AI landing page" /><br/><sub><b>Landing page</b> — a polished product site with a live preview</sub></td>
  </tr>
</table>

---

## Demo

<p align="center">
  <a href="media/super-ai-demo.mp4"><img src="assets/demo.gif" alt="Super AI product demo" width="88%" /></a>
</p>

<p align="center"><a href="media/super-ai-demo.mp4"><b>▶ Watch the full demo (4 min)</b></a></p>

---

## How it works

```mermaid
flowchart LR
  U([User]) --> F["Next.js 14 frontend<br/>TypeScript · Tailwind · Framer Motion"]
  F -->|"SSE stream"| A["FastAPI backend<br/>SQLAlchemy · Pydantic · Uvicorn"]
  A --> P["LLM router<br/>Groq · OpenAI · Gemini · Anthropic"]
  A --> R["Hybrid RAG<br/>BM25 + ChromaDB + RRF"]
  A --> T["Agent tools<br/>calculator · time · web · memory"]
  A --> D[("SQLite / PostgreSQL")]
  A --> S["Safety layer<br/>JWT · rate limit · guardrails"]
```

1. **Stream, don't wait.** The backend streams tokens over SSE and the frontend renders markdown and code as they arrive.
2. **Ground before answering.** Documents are extracted with page numbers, chunked, embedded locally with fastembed/ONNX and stored in ChromaDB. Keyword and vector results are fused with RRF.
3. **Use tools when needed.** A lightweight planner decides whether the answer needs maths, the real date, the web or your memory, and each call is surfaced to the user.
4. **Route per model.** Each chat selects the provider that serves the chosen model, so vendors live side by side without leaking into the UI.
5. **Stay safe.** bcrypt passwords, JWT access + refresh, per-user isolation, server-side image validation, sliding-window rate limits, security headers and structured JSON logs.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind CSS, Framer Motion, Recharts |
| Backend | Python FastAPI, SQLAlchemy 2.0, Pydantic v2, Uvicorn |
| Database | SQLite locally → PostgreSQL by changing one environment variable |
| Streaming | Server-Sent Events (SSE) |
| Auth | JWT (access + refresh) with bcrypt |
| LLM | Groq, OpenAI, Google Gemini and Anthropic Claude behind one provider interface |
| RAG | pypdf + python-docx, fastembed/ONNX, ChromaDB, rank-bm25, Reciprocal Rank Fusion |
| Voice | Browser Web Speech API (dictation + read-aloud, queued sentence by sentence) |
| Safety | Structured logging, dependency-free rate limiting, server-side image validation, hardened HTTP surface |

---

## Privacy & security by design

- **Per-user isolation** — you can only ever see your own chats, documents and memories.
- **No secrets in this repository** — the showcase contains only screenshots, a demo, a banner and this README.
- **Server-side validation** — uploads and images are checked on the server; the client is never trusted, and SVG is refused on purpose.
- **Rate limiting & security headers** — fair usage limits and hardened responses on every request.
- **Honest AI behaviour** — grounded answers cite their source, and the assistant says when it does not know.

---

## Project status

**Phase 6 complete** — auth, streaming chat, document RAG, agent tools, four providers, compare mode, voice mode, custom assistants and the prompt library all work end to end.

Planned next: team workspaces, shareable public chats and a signed desktop installer.

---

## Disclaimer

Super AI is a personal project. AI answers can be wrong — verify anything important. The models, providers and costs are yours to configure.

---

## Author

**Muhammad Adil** — AI & Data Science, Karachi
[GitHub](https://github.com/adilkhattak42201-del) · [LinkedIn](https://www.linkedin.com/in/muhammad-adil-744b2a35a/) · [Email](mailto:adilkhattak42201@gmail.com)

---

## License

© 2026 **Muhammad Adil** · [MIT License](LICENSE)
