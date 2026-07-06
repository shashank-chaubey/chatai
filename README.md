# MeetAI

MeetAI is a full-stack platform for running video meetings with custom AI agents. Create an agent with its own instructions, start a recorded call, and receive a transcript and AI-generated summary when the meeting ends. You can then revisit the meeting and chat with the agent using the meeting context.

## Features

- Custom AI meeting agents with user-defined instructions
- Live video and audio calls powered by Stream Video
- Realtime OpenAI voice agents inside meetings
- Automatic recording, transcription, and meeting status tracking
- Background transcript processing and AI-generated summaries
- Post-meeting transcripts, recordings, and contextual chat
- Email/password, GitHub, and Google authentication
- Free usage limits and recurring subscriptions through Polar
- Search, filtering, pagination, and responsive dashboard views

## Tech stack

- **Framework:** Next.js 15, React 19, TypeScript
- **UI:** Tailwind CSS 4, shadcn/ui, Radix UI
- **API and data fetching:** tRPC, TanStack Query
- **Database:** PostgreSQL (Neon), Drizzle ORM
- **Authentication:** Better Auth
- **Video and chat:** Stream Video, Stream Chat
- **AI:** OpenAI Realtime API and GPT-4o
- **Background jobs:** Inngest
- **Billing:** Polar

## How it works

1. A user creates an AI agent and gives it meeting instructions.
2. Creating a meeting provisions a Stream call with recording and transcription enabled.
3. When the call begins, a verified Stream webhook connects the configured agent through the OpenAI Realtime API.
4. When transcription is ready, the webhook sends an Inngest event.
5. The background job enriches the transcript with speaker details, generates a summary, and marks the meeting as completed.
6. The completed meeting exposes its recording, transcript, summary, and a chat backed by the meeting context.

## Getting started

### Prerequisites

- Node.js 20 or later
- npm
- A PostgreSQL database (the project is configured for Neon)
- Stream Video and Stream Chat apps
- An OpenAI API key
- An Inngest account or local Inngest Dev Server
- A Polar sandbox account
- GitHub and Google OAuth apps if you want social sign-in

### Installation

```bash
git clone https://github.com/shashank-chaubey/meetai.git
cd meetai
npm install
```

Create a `.env` file in the project root:

```env
# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Database
DATABASE_URL=

# Authentication providers
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Stream Video
NEXT_PUBLIC_STREAM_VIDEO_API_KEY=
STREAM_VIDEO_SECRET_KEY=

# Stream Chat
NEXT_PUBLIC_STREAM_CHAT_API_KEY=
STREAM_CHAT_SECRET_KEY=

# OpenAI
OPENAI_API_KEY=

# Polar (sandbox)
POLAR_ACCESS_TOKEN=
```

Push the schema to your database and start the app:

```bash
npm run db:push
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Webhooks and background jobs

For the complete meeting lifecycle, expose your local application through a public HTTPS tunnel and configure Stream to send Video and Chat events to:

```text
https://your-public-url.example/api/webhook
```

The handler uses Stream's signature verification. Enable the call session, transcription, recording, and new-message events used by the application.

Run Inngest locally in another terminal so transcript-processing events can reach the app:

```bash
npx inngest-cli@latest dev
```

When prompted, use the app's Inngest endpoint:

```text
http://localhost:3000/api/inngest
```

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run db:push` | Push the Drizzle schema to PostgreSQL |
| `npm run db:studio` | Open Drizzle Studio |
| `npm run dev:webhook` | Start the configured ngrok development tunnel |

## Project structure

```text
src/
├── app/                 # App Router pages and API routes
├── components/          # Shared application and UI components
├── db/                  # Drizzle connection and schema
├── inngest/             # Background client and meeting processor
├── lib/                 # Auth, Stream, Polar, and shared utilities
├── modules/             # Feature modules: agents, meetings, calls, and billing
└── trpc/                # tRPC setup, client, and application router
```

## Deployment

Deploy the Next.js app to a platform such as Vercel, add the environment variables above, and push the database schema. Then configure Stream webhooks with the production `/api/webhook` URL and connect the deployed `/api/inngest` endpoint to Inngest.

The Polar client currently uses the sandbox environment. Change that configuration before accepting production payments.
