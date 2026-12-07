<div align="center">

<img src="public/logo.svg" alt="Veltrix logo" width="72" />

# Veltrix

**Describe an app in plain English. An AI agent writes it, runs it, and hands you a live preview.**

![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC_11-2596BE?logo=trpc&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)

[How it works](#how-it-works) · [Engineering highlights](#engineering-highlights) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally)

<img src="docs/home.png" alt="Veltrix home page with a prompt box and starter templates" width="900" />

</div>

## Overview

Veltrix is a full-stack AI app builder. You type a prompt such as *"Build a kanban board with drag and drop"*, and a coding agent installs packages, writes files and runs commands inside an isolated cloud sandbox. You get back a working Next.js app to use in the browser, with its source code alongside.

### Features

- **Chat to build:** start from your own prompt or one of eight templates, then send follow-up messages in the same project.
- **Live preview:** use the generated app next to the chat, or open it in a new tab.
- **Code explorer:** browse the generated files in a tree view with syntax highlighting and one-click copy.
- **Saved projects:** every conversation and generated version is stored, so you can go back to earlier results.
- **Accounts and plans:** sign-in, a pricing page, and monthly credits (5 on Free, 100 on Pro).
- **Light and dark themes** with resizable panels.

## How it works

```mermaid
flowchart LR
    User([User]) -->|prompt| UI[Next.js UI]
    UI -->|tRPC mutation| API[API: auth and credit check]
    API -->|save message| DB[(PostgreSQL)]
    API -->|code-agent/run event| Job[Inngest background job]
    Job <-->|reason and call tools| LLM[Gemini 2.5 Flash]
    Job <-->|run commands, read and write files| Box[E2B sandbox running Next.js]
    Job -->|save summary, files, preview URL| DB
    UI -->|poll for results| DB
    Box -->|live preview in iframe| UI
```

1. The API checks the user's session and credits, saves the message, and sends an event. The request returns without waiting for the AI.
2. A background job starts a sandbox from a prebuilt Next.js and shadcn/ui image.
3. The agent works in a loop with three tools: `terminal`, `createOrUpdateFiles` and `readFiles`. It stops when it produces a task summary or reaches 10 iterations.
4. Two smaller agents turn that summary into a title and a friendly reply.
5. The result is saved, and the UI shows the new preview.

## Engineering highlights

| Challenge | Approach | Code |
| --- | --- | --- |
| AI generation takes too long for a normal web request | Event-driven background job, with sandbox calls and database writes split into separate Inngest steps so completed steps aren't repeated on a retry | [`inngest/functions.ts`](src/inngest/functions.ts) |
| AI-generated code can't be trusted on the app server | Commands and generated apps run only in a separate E2B sandbox with a limited lifetime | [`sandbox-templates/nextjs`](sandbox-templates/nextjs) |
| An agent can loop forever or fail halfway | Iteration limit, an explicit completion signal, command errors returned to the agent so it can correct itself, and a clear error message if nothing was built | [`inngest/functions.ts`](src/inngest/functions.ts) |
| Each generation costs money | Credits stored in PostgreSQL and checked on the server before a job starts, with limits based on the user's plan | [`lib/usage.ts`](src/lib/usage.ts) |
| Users must only see their own projects | Protected tRPC procedures, with project and message queries scoped to the signed-in user | [`trpc/init.ts`](src/trpc/init.ts) |
| Client and server can drift apart | Types shared from the Prisma schema through tRPC to React, with Zod validating input | [`trpc/routers/_app.ts`](src/trpc/routers/_app.ts) |

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui |
| Data fetching and forms | TanStack Query, React Hook Form, Zod |
| API | tRPC 11 |
| Database | PostgreSQL, Prisma |
| AI agent | Inngest AgentKit, Google Gemini 2.5 Flash |
| Background jobs | Inngest |
| Code execution | E2B cloud sandboxes |
| Auth and billing | Clerk |

## Project structure

```text
src/
├── app/            Pages, layouts and API routes
├── modules/        Features (home, projects, messages, usage) with their UI and server code
├── inngest/        Coding agent, its tools and the background job
├── trpc/           API setup, auth middleware and root router
├── components/     Shared UI, code viewer and file explorer
├── lib/            Database client, credit tracking and helpers
└── prompts.ts      System prompts for the agents
prisma/             Database schema and migrations
sandbox-templates/  Image used for each sandbox
```

## Run it locally

You need Node.js 20+, a PostgreSQL database, and accounts with [Clerk](https://clerk.com), [E2B](https://e2b.dev) and [Google AI Studio](https://aistudio.google.com).

**1. Clone and install**

```bash
git clone https://github.com/Honney9/veltrix.git
cd veltrix
npm install
```

**2. Create a `.env` file** in the project root

```env
DATABASE_URL="postgresql://user:password@localhost:5432/veltrix"
NEXT_PUBLIC_APP_URL="http://localhost:3000"

GEMINI_API_KEY=""
E2B_API_KEY=""

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=""
CLERK_SECRET_KEY=""
NEXT_PUBLIC_CLERK_SIGN_IN_URL="/sign-in"
NEXT_PUBLIC_CLERK_SIGN_UP_URL="/sign-up"
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL="/"
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL="/"
```

To use the pricing page, enable Billing in Clerk and create a plan with the key `pro`.

**3. Set up the database**

```bash
npx prisma migrate deploy
```

**4. Build the sandbox template**, with `E2B_API_KEY` also set in your shell

```bash
cd sandbox-templates/nextjs
npx @e2b/cli template create your-template-name -c "/compile_page.sh"
cd ../..
```

Then replace `veltrix-test-2` in [`src/inngest/functions.ts`](src/inngest/functions.ts) with your template name.

**5. Start the app and the job runner** in two terminals

```bash
npm run dev
```

```bash
npx inngest-cli@latest dev
```

Open [localhost:3000](http://localhost:3000) for the app, and [localhost:8288](http://localhost:8288) to watch each agent run step by step.

## Current limitations and next steps

- **Previews expire** about 30 minutes after a build finishes. The code stays saved, so the next step is to rebuild a preview from it on demand.
- **Follow-up prompts start in a fresh sandbox** and rely on recent chat history. Restoring the previous files first would make edits more precise.
- **The UI polls every two seconds.** Streaming the agent's progress would feel faster and reduce requests.
- **There are no automated tests yet.** Credit limits and project access rules are the first places to add them.

---

<div align="center">

Built by [Honney9](https://github.com/Honney9). If you found this interesting, a ⭐ is appreciated.

</div>
