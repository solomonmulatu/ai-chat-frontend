# chat-ui

This is my **personal self-learning frontend** — the UI I built to practice React and Next.js by connecting to my own Python backend. It is the visual half of the full-stack chat app I put together while learning AI APIs in [FirstPythonProject](https://github.com/solomonmulatu/30-days-ai-learning) (`D_16_connect_ai_api`).

I learn by building: start simple, polish the UI, add features one at a time (markdown, history sidebar, persistence), and wire it to a real FastAPI + LangChain server.

---

## Overview

A chat interface for **Google Gemini** (`gemini-2.5-flash`), powered by my FastAPI backend with **LangChain conversation memory**. I send messages from the browser, the backend keeps session history, and the UI shows formatted replies with a sidebar for past conversations.

**What I built on top of the default Next.js template:**
- Full chat layout with header, message area, and input footer
- Real-time messaging against `http://127.0.0.1:8000`
- Markdown rendering for AI responses
- Conversation history sidebar with localStorage persistence
- Mobile-friendly responsive design with dark mode support

---

## Features

### Chat experience
- Send messages with **Enter** (Shift+Enter for a new line)
- Auto-growing textarea
- Typing indicator while waiting for the AI
- Suggestion chips on the empty state to start quickly
- Smooth scroll to the latest message
- User and AI message bubbles with timestamps

### Markdown rendering
AI replies are rendered with **react-markdown** + **remark-gfm**:
- Headings, bold, italic, lists
- Links (open in a new tab)
- Blockquotes and tables
- Inline code and fenced code blocks
- **Copy button** on code blocks

### History sidebar
- Lists all past conversations, grouped by date (Today, Yesterday, etc.)
- Auto-generated titles from the first user message
- Click to switch between chats
- Delete conversations (clears local storage and backend session)
- **New chat** starts a fresh session
- Collapsible on mobile via hamburger menu; always visible on desktop

### Persistence
- Conversations saved in **localStorage** — survive page refresh
- Each chat has a unique `session_id` sent to the backend
- Falls back to `GET /chat/history/{session_id}` if local data is missing

---

## Project Structure

```
chat-ui/
├── app/
│   ├── components/
│   │   ├── chat-sidebar.tsx      # History panel — list, switch, delete chats
│   │   └── message-content.tsx   # Markdown renderer for AI messages
│   ├── lib/
│   │   └── chat-storage.ts       # localStorage helpers, types, date grouping
│   ├── globals.css               # Theme, animations, scrollbar styles
│   ├── layout.tsx                # Root layout, Geist fonts, metadata
│   └── page.tsx                  # Main chat page — state, API calls, UI
├── public/                       # Static assets
├── package.json
└── README.md
```

---

## How It Connects to the Backend

This frontend talks to **D_16_connect_ai_api** in my Python project:

| Frontend action | API call |
|---|---|
| Send a message | `POST /chat` with `{ message, session_id }` |
| Delete a chat | `POST /chat/clear` with `{ session_id }` |
| Load server history | `GET /chat/history/{session_id}` |

The `session_id` is a UUID — one per conversation. The backend uses LangChain `InMemoryChatMessageHistory` so Gemini remembers context within each session.

```
Browser (chat-ui)          FastAPI (D_16)              Gemini
     │                          │                        │
     │  POST /chat              │                        │
     │  { message, session_id } │                        │
     │ ────────────────────────>│  LangChain chain       │
     │                          │ ──────────────────────>│
     │                          │<────────────────────── │
     │<──────────────────────── │  { response }          │
     │  render markdown         │                        │
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| **Next.js 16** | React framework, App Router |
| **React 19** | UI components and state |
| **TypeScript** | Type-safe code |
| **Tailwind CSS 4** | Styling and responsive layout |
| **react-markdown** | Render AI replies as formatted HTML |
| **remark-gfm** | GitHub-flavored markdown (tables, etc.) |
| **Geist font** | Typography via `next/font` |

---

## Getting Started

### 1. Start the backend

From my Python project:

```bash
cd path/to/FirstPythonProject/D_16_connect_ai_api
pip install -r requirements.txt
uvicorn main:app --reload
```

Make sure `.env` has `GEMINI_API_KEY` set. The API runs at **http://127.0.0.1:8000**.

### 2. Install and run the frontend

```bash
cd chat-ui
npm install
npm run dev
```

Open **http://localhost:3000**.

### 3. Build for production

```bash
npm run build
npm start
```

---

## What I Learned Building This

1. **React state** — managing messages, loading state, and session IDs with `useState` and `useEffect`
2. **Client components** — `"use client"` for interactive UI in the Next.js App Router
3. **Fetching APIs** — `fetch` to a local FastAPI server, handling errors gracefully
4. **localStorage** — persisting conversations and restoring them on page load
5. **Component structure** — splitting UI into `ChatSidebar`, `MessageContent`, and storage helpers
6. **Markdown in React** — custom renderers for code blocks, links, and tables
7. **Responsive design** — mobile sidebar overlay vs desktop fixed panel with Tailwind
8. **Full-stack flow** — how a frontend session ID maps to backend LangChain memory

---

## Configuration

The API URL is set in `app/page.tsx`:

```typescript
const API_BASE = "http://127.0.0.1:8000";
```

Change this if the backend runs on a different host or port.

CORS on the backend must allow `http://localhost:3000` and `http://127.0.0.1:3000` (already configured in D_16).

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm start` | Run production server |
| `npm run lint` | Run ESLint |

---

## Related Project

| Repo | Role |
|---|---|
| **FirstPythonProject** / `D_16_connect_ai_api` | FastAPI backend, LangChain, Gemini |
| **chat-ui** (this repo) | Next.js frontend |

Together these form the full-stack chat app I built while teaching myself Python, AI APIs, and modern frontend development.

---

*My self-paced learning journey on the frontend — from a blank Next.js app to a polished Gemini chat UI.*
