# Thinkora

**An AI chat assistant with streamed replies, saved conversations and per-user accounts.**

Thinkora is a full-stack AI chat app built on Next.js. You sign in, start a chat, and the assistant's reply streams in word by word, with Markdown, code highlighting, math and diagrams rendered as it arrives.

Every conversation and message is stored in PostgreSQL, so your chat history is in the sidebar whenever you come back. If the AI provider fails, Thinkora shows a clear message and a Retry button.

---

## Key features

| Feature | What it does |
| --- | --- |
| **Streaming replies** | Assistant responses stream token by token through the Vercel AI SDK. |
| **Rich Markdown** | Replies render with Streamdown: code blocks with Shiki highlighting, math, Mermaid diagrams and CJK text. |
| **Saved conversations** | Every chat and message is stored in PostgreSQL and reloaded when you reopen it. |
| **Chat sidebar** | Lists your conversations by most recent activity, with rename, pin and delete. |
| **Auto titles** | A new chat takes its title from your first message. |
| **Empty-chat reuse** | Starting a new chat reuses an existing empty one instead of creating duplicates. |
| **Per-chat model and prompt** | Each conversation can override the model and the system prompt (default `gpt-4o-mini`). |
| **Friendly AI errors** | Invalid keys, exhausted credits, rate limits and outages show a plain message with a Retry button. |
| **Authentication** | Clerk handles sign-in; every route except sign-in is protected. |
| **User onboarding** | A Clerk user is synced into the database on first visit. |
| **Ownership checks** | The chat API only answers for conversations that belong to the signed-in user. |
| **Light and dark themes** | Theme switching with `next-themes`. |

---

## Tech stack

**Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui, Base UI, lucide-react

**Backend:** Next.js Route Handlers, Server Actions, Clerk middleware (`proxy.ts`)

**Data and AI:**

- **PostgreSQL + Prisma 7:** users, conversations and messages, using the `@prisma/adapter-pg` driver adapter.
- **Vercel AI SDK:** `streamText` on the server and `useChat` on the client.
- **OpenAI:** chat completions through `@ai-sdk/openai`.
- **TanStack Query:** caching and mutations for conversations and messages.
- **Streamdown + Shiki:** streaming Markdown rendering with syntax highlighting.

**Infrastructure:** Vercel for hosting, a managed PostgreSQL database, Clerk for auth.

---

## Architecture

```mermaid
flowchart LR
    U[Browser] -->|useChat| API[/api/chat/]
    U -->|Server Actions + React Query| SA[Conversation & message actions]
    API --> C{Clerk auth}
    SA --> C
    API -->|streamText| OAI[OpenAI]
    API --> DB[(PostgreSQL via Prisma)]
    SA --> DB
```

### 1. Starting a chat

```
Click "New chat"
  1. startNewChat() looks for an existing empty conversation
  2. Reuses it, or creates a new "New Chat" row
  3. Redirects to /c/[id]
```

### 2. Sending a message

1. The client sends the new message and the conversation id to `POST /api/chat`.
2. The route:
   - checks the Clerk session and that the conversation belongs to the user,
   - loads earlier messages from the database,
   - saves the user message (skipped if it is already stored, so retries are safe).
3. `streamText` calls OpenAI with the conversation's model and system prompt.
4. The reply streams back to the browser as AI SDK UI message parts.
5. When the stream ends, the final messages are saved. Empty assistant messages from a failed reply are dropped.

### 3. Handling errors

The server logs the full error, but the browser only gets a user-safe message from `getFriendlyAIErrorMessage`, which recognises invalid keys, missing credits, rate limits and provider outages. The chat view shows that message above the composer with a Retry button.

---

## Project structure

```
thinkora/
├── app/
│   ├── (auth)/sign-in/         # Clerk sign-in page
│   ├── (root)/                 # Home (greeting) and /c/[id] chat pages
│   └── api/chat/route.ts       # Streaming chat endpoint
├── features/
│   ├── ai/                     # Model selection, chat persistence, error messages
│   ├── auth/                   # Onboarding and requireUser()
│   ├── conversation/           # Sidebar, chat view, composer, React Query hooks
│   ├── home/                   # startNewChat action
│   └── messages/               # Message actions and hooks
├── components/                 # shadcn/ui and AI chat elements
├── lib/                        # Prisma client, highlighter, utils
├── prisma/                     # schema.prisma and migrations
├── prisma7.config.ts           # Prisma config (schema, migrations, DATABASE_URL)
└── proxy.ts                    # Clerk middleware protecting all routes
```

Code is grouped by feature: each folder under `features/` holds its own server actions, hooks, components and utilities.

---

## Data model

| Model | Key fields |
| --- | --- |
| `User` | `clerkId`, `email`, `firstName`, `lastName`, `imageUrl` |
| `Conversation` | `title`, `model`, `systemPrompt`, `isPinned`, `isArchived`, `lastMessageAt` |
| `Message` | `role` (`USER`, `ASSISTANT`, `SYSTEM`, `TOOL`), `status`, `content`, `parts` (JSON), `metadata` |

Deleting a user removes their conversations, and deleting a conversation removes its messages.

---

## Running it locally

### Prerequisites

- [Bun](https://bun.sh) (or Node.js 20+ with npm)
- A PostgreSQL database
- A [Clerk](https://clerk.com) application
- An [OpenAI](https://platform.openai.com) API key

### 1. Install dependencies

Installing also runs `prisma generate`.

```bash
git clone https://github.com/fazilshafibhat/Thinkora.git
cd Thinkora
bun install
```

### 2. Add environment variables

Create a `.env` file in the project root (see the table below).

### 3. Set up the database

```bash
bunx prisma migrate deploy --config prisma7.config.ts
```

### 4. Start the app

```bash
bun dev
# http://localhost:3000
```

### Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Yes | Clerk publishable key |
| `CLERK_SECRET_KEY` | Yes | Clerk secret key |
| `OPENAI_API_KEY` | Yes | OpenAI API key for chat replies |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL` | No | Set to `/sign-in` to use the in-app sign-in page |

---

## Deployment (Vercel)

- **Build:** the default Next.js preset works. `postinstall` runs `prisma generate`, so the Prisma client exists at build time.
- **Database:** use a hosted PostgreSQL database and run `prisma migrate deploy` against it before the first deploy.
- **Auth:** add the Clerk keys and your production domain in the Clerk dashboard.
- **AI:** set `OPENAI_API_KEY` in the Vercel project's environment variables.

---

## Engineering highlights

- **Safe retries:** the chat route checks whether a message is already stored before saving it, so a Retry never duplicates it.
- **Clean history:** empty assistant messages from failed streams are filtered out before saving.
- **User-safe errors:** provider errors are mapped to plain messages; raw errors stay in the server logs.
- **Ownership on every request:** conversations are always looked up by both `id` and `userId`.
- **Indexed queries:** conversation and message indexes match the sidebar's sort order and the chat's load order.
- **Feature folders:** server actions, hooks and components live together by feature.

---

## Author

**Fazil Shafi** · [GitHub @fazilshafibhat](https://github.com/fazilshafibhat)
