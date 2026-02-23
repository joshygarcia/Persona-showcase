# Persona Engine - Public Showcase

Persona Engine is a production AI workflow SaaS for creators.

Live app: `https://persona-web-kohl.vercel.app`

## About This Repository

This repository is a portfolio/case-study showcase.

- Product source code is private.
- This public repo highlights architecture, product scope, and engineering outcomes.

## What I Built

- Full-stack AI SaaS with Next.js frontend and NestJS API
- Node-based workflow studio for reusable prompt/media pipelines
- Async media generation orchestration with idempotent jobs and SSE status updates
- Stripe credit billing with webhook idempotency
- Production deployment on Vercel + Google Cloud Run with GitHub Actions

## Impact

- Problem: creators often use disconnected tools for prompting, generation, and asset tracking.
- Solution: Persona Engine unifies these workflows into one studio with reusable systems and built-in billing.
- Technical complexity: auth, async orchestration, realtime sync, and payment settlement across split cloud services.

## Stack

- Next.js 15, React 19, Tailwind CSS, React Flow
- NestJS 10, Prisma, PostgreSQL
- Supabase (auth + realtime)
- Stripe (payments + webhooks)
- Google Cloud Run + Artifact Registry + Secret Manager
- GitHub Actions CI/CD

## Notes

If you want a walkthrough (architecture, trade-offs, rollout process), open an issue in this repository.
