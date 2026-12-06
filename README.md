# GenAI SaaS Platform (Monorepo)

A production-shaped Full-Stack GenAI SaaS: Next.js frontend, FastAPI AI Agent
service, billing service, Postgres + pgvector + Redis, Stripe billing, and
streaming AI chat. This repo is a complete, runnable scaffold — wire in your
own LLM keys and Stripe keys to go live.

## Architecture

```
                         ┌─────────────────────┐
  Web / Mobile  ───────► │   API Gateway        │  (Next.js API routes / Kong)
                         │ auth · rate-limit ·   │
                         │ routing               │
                         └─────┬──────┬──────┬───┘
                               │      │      │
                 ┌─────────────┘      │      └─────────────┐
                 ▼                    ▼                     ▼
        ┌────────────────┐  ┌──────────────────┐  ┌──────────────────┐
        │ App Logic Svc  │  │ AI Agent Service  │  │ Billing Service  │
        │ (Next.js API   │  │ (FastAPI)         │  │ (FastAPI/Node)   │
        │  routes +      │  │ LiteLLM router,   │  │ Stripe webhooks, │
        │  Prisma)       │  │ tools, streaming  │  │ plans, usage     │
        └───────┬────────┘  └─────────┬─────────┘  └────────┬─────────┘
                │                     │                      │
                └──────────┬──────────┴───────────┬──────────┘
                           ▼                       ▼
                  ┌─────────────────┐      ┌───────────────┐
                  │ PostgreSQL +    │      │ Redis         │
                  │ pgvector        │      │ cache/queue/  │
                  │ (users, orgs,   │      │ rate-limit    │
                  │  convos, usage) │      │               │
                  └─────────────────┘      └───────────────┘
```

## Stack

| Layer      | Choice |
|------------|--------|
| Frontend   | Next.js 14 (App Router) + Tailwind + shadcn/ui |
| Auth       | NextAuth (Credentials + Google OAuth), JWT sessions |
| App API    | Next.js Route Handlers + Prisma ORM |
| AI Service | FastAPI + LiteLLM (OpenAI/Anthropic/local) + SSE streaming |
| Billing    | FastAPI + Stripe (subscriptions, metered usage) |
| DB         | PostgreSQL 16 + pgvector extension |
| Cache/RL   | Redis 7 |
| Infra      | Docker Compose (dev), k8s manifests (prod), Vercel option for web |

## Monorepo layout

```
genai-saas/
├── apps/web/                 # Next.js 14 app (frontend + App Logic API)
│   ├── app/                  # App Router pages & API routes
│   ├── components/           # UI components (shadcn-based)
│   ├── lib/                  # auth, db, rate-limit, api clients
│   └── prisma/               # schema.prisma + migrations
├── services/ai-agent/        # FastAPI AI Agent microservice
│   └── app/
│       ├── routers/          # /chat (SSE), /tools, /embeddings
│       ├── core/             # llm router (LiteLLM), auth, rate-limit
│       └── tools/            # pluggable agent tools
├── services/billing/         # FastAPI billing microservice (Stripe)
├── packages/shared/          # shared TS types / zod schemas
└── infra/
    ├── docker/                # docker-compose.yml, Dockerfiles
    └── k8s/                   # production manifests
```

## Local development

```bash
cp .env.example .env            # fill in keys
docker compose -f infra/docker/docker-compose.yml up -d   # postgres, redis
cd apps/web && npm install && npx prisma migrate dev && npm run dev
cd services/ai-agent && pip install -r requirements.txt && uvicorn app.main:app --reload --port 8001
cd services/billing && pip install -r requirements.txt && uvicorn app.main:app --reload --port 8002
```

Web: http://localhost:3000 · AI service: http://localhost:8001/docs · Billing: http://localhost:8002/docs

## Deployment (production)

- **Web app**: Vercel (recommended) or Docker image behind the gateway.
- **AI Agent + Billing services**: containerize (Dockerfiles provided) and run on
  ECS Fargate / Cloud Run / GKE / EKS. Put them behind an API Gateway (Kong,
  AWS API Gateway, or a Next.js edge proxy) for auth + rate limiting.
- **Postgres**: managed instance (RDS, Neon, Supabase) with the `vector`
  extension enabled (`CREATE EXTENSION IF NOT EXISTS vector;`).
- **Redis**: managed (Upstash, ElastiCache).
- **Secrets**: inject via platform secret manager, never commit `.env`.
- **Stripe**: register the production webhook endpoint
  `POST /api/webhooks/stripe` and set `STRIPE_WEBHOOK_SECRET`.
- See `infra/k8s/` for example Deployment/Service/Ingress manifests.

## Core flows implemented

1. **Auth** — NextAuth credentials + OAuth, JWT session, Prisma adapter.
2. **Dashboard** — projects, usage, plan status.
3. **Chat** — streaming AI responses (SSE) proxied from Next.js to the AI
   Agent service, with conversation history persisted to Postgres and
   embeddings stored in pgvector for retrieval (RAG-ready).
4. **Billing** — Stripe Checkout for plan upgrade, webhook to sync
   subscription status, usage-based rate limiting via Redis.
5. **Rate limiting & gateway concerns** — handled in `apps/web/middleware.ts`
   and `services/ai-agent/app/core/rate_limit.py`.
