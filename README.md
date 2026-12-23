# PUCHO

**Live app:** https://pucho-ai.vercel.app

> **Bas Pucho.** — Ask anything. Pucho everything.

PUCHO is a fast, friendly AI assistant. It streams answers from the AI provider you connect, keeps your conversations and projects, reads files, and talks in your language.

## What you can do

- **Streaming chat** — answers appear as they are written.
- **Modes** — fast, think, code, study, and research.
- **Projects and files** — keep chats in projects and attach images, PDFs, and documents.
- **Your language** — chat in English, Hindi, Bengali, or Hinglish.
- **Read aloud** — the browser can speak answers.
- **Private keys** — the AI provider key stays on the server and never reaches the browser.
- **Saved history** — chats, messages, projects, files, and settings are stored in SQLite locally or libSQL/Turso on Vercel.

## How it works

```text
browser ──HTTP/SSE──▶ PUCHO server ──HTTPS──▶ AI provider API ──▶ model
                          │
                          └── SQLite (chats, messages, projects, files, settings)
                              node:sqlite locally · libSQL/Turso on Vercel
```

## Tech stack

- **Frontend:** React, TypeScript, Vite
- **Server:** Node.js, Express
- **Streaming:** Server-Sent Events (SSE)
- **Database:** `node:sqlite` locally, libSQL/Turso on Vercel
- **Files:** local disk locally, Vercel Blob on Vercel
- **AI provider:** any OpenAI-compatible API, such as Groq
- **Hosting:** Vercel

## Run locally

You need Node.js 22.5 or later.

```bash
npm install
cp .env.example .env
# Add GROQ_API_KEY and GROQ_API_URL in .env
npm run dev
```

The client and server start together. Open the local URL shown in the terminal.

## Environment variables

See `.env.example` for the full list. The main ones are:

| Name | What it does |
| --- | --- |
| `GROQ_API_KEY` | Your AI provider key. Server-side only. |
| `GROQ_API_URL` | OpenAI-compatible API base URL. |
| `GROQ_MODEL` | Optional single model for all modes. |
| `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN` | Remote database for Vercel. |
| `BLOB_READ_WRITE_TOKEN` | File storage on Vercel. |
| `TAVILY_API_KEY` / `SERPER_API_KEY` / `BRAVE_SEARCH_API_KEY` | Optional web search for research mode. |

## Build and test

```bash
npm run build
npm test
npm run typecheck
```

## Deploy

The repo has a Vercel entry at `api/index.js`. Import the repo in Vercel, add the environment variables, and deploy. Use Turso for the database and Vercel Blob for uploads, because Vercel functions do not keep local files.

## Project layout

```text
client/          React frontend
server/          Express server, routes, database, storage, AI services
api/index.js     Vercel serverless entry
tests/           Node test files
scripts/         Local smoke test and mock provider
```

## License

MIT License. Copyright (c) 2026 Nirmalya Biswas. See [LICENSE](LICENSE) for the full text.
