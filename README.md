# Persona Engine - Public SaaS Case Study

Persona Engine is an AI workflow SaaS for creators. Users build reusable node-based pipelines to generate image/video content, organize creative assets, and purchase credits inside the product.

Live app: `https://persona-web-kohl.vercel.app`

## About This Repository

This repository is a product showcase/case study. Source code is private.

What is included here:

- Product positioning and problem/solution framing
- Architecture overview and engineering decisions
- Visual proof (screenshots/GIFs)
- Resume-ready outcomes

What is intentionally excluded:

- Production source code
- Deployment workflows and infrastructure configuration
- Environment templates, secrets, and internal schema details

## Problem -> Solution -> Impact

- Problem: creators often juggle separate tools for prompting, generation, and asset management.
- Solution: Persona Engine unifies those steps in one workflow studio with reusable prompt/media nodes and integrated billing.
- Impact: faster iteration loops, cleaner creative handoffs, and a productized path from generation to monetization.

## What I Built

- A full-stack SaaS with a React/Next.js frontend and NestJS API backend
- A node-based studio UX for reusable content pipelines
- Async generation orchestration with idempotent job execution and streaming status updates
- Stripe credit monetization with replay-safe webhook settlement
- Production deployment and operations on Vercel + Google Cloud Run

## Architecture (High Level)

```mermaid
flowchart LR
  U[Creator] --> W[Web App\nNext.js + React]
  W --> A[API\nNestJS]
  A --> DB[(PostgreSQL)]
  A --> AI[AI Provider APIs]
  A --> ST[Stripe]
  W --> SB[Supabase\nAuth + Realtime]
  A --> CR[Cloud Run]
  W --> V[Vercel]
```

Architecture notes:

- Frontend focuses on canvas/workflow UX and real-time feedback.
- Backend handles auth boundaries, orchestration, billing, and persistence.
- Cloud deployment separates web and API services for independent scaling.

## Product Scope

- Authenticated creator studio
- Node-based workflow canvas for text/image/video pipelines
- Reusable creative systems (prompt lists, media lists, identity context)
- Billing dashboard and credit transaction visibility
- Admin-level operational visibility (high-level)

## Visual Proof

> Add your latest product visuals under `assets/`.

Suggested files:

- `assets/home.png` (hero or product overview)
- `assets/studio-canvas.png` (core workflow UI)
- `assets/billing.png` (monetization proof)
- `assets/demo.gif` (20-40 second interaction loop)

Example embed block:

```md
![Persona Home](assets/home.png)
![Studio Canvas](assets/studio-canvas.png)
![Billing](assets/billing.png)
![Demo GIF](assets/demo.gif)
```

## Tech Stack

- Frontend: Next.js 15, React 19, Tailwind CSS, React Flow
- Backend: NestJS 10, Prisma, PostgreSQL
- Auth and Realtime: Supabase
- Payments: Stripe
- Cloud: Google Cloud Run, Artifact Registry, Secret Manager
- Delivery: Vercel + GitHub Actions

## Redacted API Contract Snippet (Safe Example)

```http
POST /api/v1/workflows/execute
Authorization: Bearer <token>
Content-Type: application/json

{
  "workspaceId": "<workspace-id>",
  "nodeId": "<node-id>",
  "input": {
    "prompt": "cinematic portrait in warm light",
    "aspectRatio": "16:9"
  },
  "idempotencyKey": "<client-generated-key>"
}
```

```json
{
  "jobId": "<job-id>",
  "status": "queued"
}
```

## Simplified Pseudocode (Workflow Execution)

```text
validateAuth(token)
assertWorkspaceAccess(user, workspaceId)
dedupeByIdempotencyKey(idempotencyKey)
job = createWorkflowJob(payload)
enqueue(job)
while job not complete:
  pollOrStreamProviderStatus(job)
  persistProgress(job)
return finalMediaResult(job)
```

## Public Roadmap (High Level)

- Improve onboarding and first-run template experience
- Expand media pipeline node library
- Add richer analytics for workflow performance
- Harden collaborative editing and realtime conflict handling

## Resume-Ready Highlights

- Built and launched a production AI SaaS with node-based workflow UX and integrated credit monetization.
- Implemented asynchronous orchestration with idempotency and real-time status delivery for long-running generation jobs.
- Delivered a split cloud deployment architecture with operational runbooks and production rollout validation.

## Optional Demo Video

If available, add a short walkthrough video link here:

- `https://www.loom.com/share/<your-video-id>`

## Contact

If you want a deeper technical walkthrough, open an issue in this repository.
