# Pucho-Web

> **Bas Pucho.** — Ask anything. Pucho everything.


Pucho-Web is a fast, intelligent, friendly AI assistant. It streams answers from the AI provider you connect it to, keeps every conversation, understands projects and files, and talks in your language. It has its own identity — minimal black & white, glass used sparingly — and none of the usual AI-clone furniture.

```
browser ──HTTP/SSE──▶ Pucho-Web server ──HTTPS──▶ AI provider API ──▶ model
                          │
                          └── SQLite (chats, messages, projects, files, settings)
                              node:sqlite locally · libSQL/Turso on Vercel
```

The provider API key is read from the environment **inside the server process only**. It is never sent to the browser, never bundled, and `.env` is git-ignored.
