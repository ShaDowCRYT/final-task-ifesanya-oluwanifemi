
# Final Graduation Task Submission

## Target Roles

- **Primary Role:** Product Engineer
- **Secondary Role:** Design Engineer

---

# Part 1: Job Preparation and Hunting

### 1.1 Job Post Research

Checked on 12 November 2026.

| No. | Company | Job Advertisement | Tools Named | Location / Eligibility |
|---|---|---|---|---|
| 1 | Ojin | [Product Engineer](https://job-boards.eu.greenhouse.io/ojin/jobs/4716174101) | TypeScript, React, Node.js, Python, WebRTC, WebSockets, AWS | CET ±2 hours. Lagos fits. |
| 2 | Prezly | [Product Engineer](https://careers.prezly.com/product-engineer) | PHP, Symfony, Postgres, React, Next.js, AI coding tools | CET ±2 hours. Lagos fits. |
| 3 | AI Scaling | [Senior Full-Stack Product Engineer](https://wellfound.com/jobs/4617750-senior-full-stack-product-engineer) | React, TypeScript, Vite, React Query, Tailwind, Supabase, Postgres, Vitest, Playwright | Worldwide, 4 hours overlap with US Eastern. |
| 4 | Awell | [Product Engineer](https://awellhealth.com/careers/product-engineer) | TypeScript, React, Next.js | Global remote, US hours. |
| 5 | Linear | [Product Engineer](https://linear.app/careers/0c7c2e26-0a98-42cf-a47c-9a3999fb513b) | React, TypeScript, Node, GraphQL, PostgreSQL, Redis, Google Cloud | North America only. |
| 6 | VIBOA | [Product Engineer](https://viboa.co/careers/product-engineer) | TypeScript, Next.js, React, Tailwind, Postgres, Vercel | EU only. |
| 7 | Terrific | [Product Engineer](https://jobs.lever.co/terrific-innovation/3a9f9015-c96b-4837-99da-53c963f9558f) | Node.js, TypeScript, SQL, BigQuery, Pub/Sub | Europe-based. |
| 8 | Search Atlas | [Product Engineer](https://www.hacker-careers.com/job/search-atlas/product-engineer-pm/75b43cd3-486d-4f5f-b500-d8ed685ebd64) | Python, Django, TypeScript, React, Next.js, SQL, Claude Code | Anywhere, EST hours. Archived listing. |
| 9 | Kollabit | [AI Product Engineer](https://kollabit.ca/company/careers/ai-product-engineer/) | TypeScript or Python, LLM APIs, RAG, vector databases, Vercel, Cloudflare Workers | Canada, or contract from abroad. |
| 10 | Smart Bricks | [Product Engineer (AI)](https://smart-bricks.com/careers/product-engineer-ai) | Full-stack web apps, LLMs and AI APIs | Remote-first, depending on location. |

### 1.1 Skills Analysis

| No. | Skill / Tool | Posts naming it | My Assessment | Current Evidence / Gap | Where I will prove it |
|---|---|---|---|---|---|
| 1 | End-to-end ownership | 10/10 | I can do this but have no proof | My projects show parts of the lifecycle. | Rota, Matinee |
| 2 | Full-stack development | 9/10 | I can do this but have no proof | I need a stronger end-to-end production case study. | Rota, Matinee |
| 3 | TypeScript | 8/10 | I can prove this | Dev and Design bootcamp assignments: [ADD LINK] | Rota, Matinee |
| 4 | React | 7/10 | I can prove this | GObuddy and bootcamp projects: [ADD LINK] | Matinee |
| 5 | AI tools and LLMs | 7/10 | I can do this but have no proof | I use AI tools in my workflow, but have not yet shipped an LLM feature. | Part 4 (RAG) |
| 6 | PostgreSQL / SQL | 6/10 | I can prove this | Property Listings API with PostgreSQL and migrations: [ADD LINK] | Rota, Matinee |
| 7 | UI/UX polish | 5/10 | I can do this but have no proof | Matinee can provide stronger evidence. | Matinee |
| 8 | Cloud and hosting | 5/10 | I can prove this (Vercel only) | Deployed Calorie Tracker on Vercel: [ADD LINK]. No AWS or Google Cloud yet. | Rota and Matinee backends |
| 9 | Next.js | 4/10 | I can prove this | Bootcamp projects use Next.js: [ADD LINK] | Part 4 chat app (if web) |
| 10 | Node.js | 3/10 | I can prove this | Bootcamp project on a Node.js server: [ADD LINK] | Rota, Matinee |

### Job Hunt Tracker

Link (view-only): [ADD LINK WHEN READY]
---

# Part 2: Mobile Applications

## Rota

# Rota submission

## Rota links

| Item | Link |
| --- | --- |
| GitHub repository | `https://github.com/ShaDowCRYT/rota` |
| Android build (preview) | `https://expo.dev/accounts/shadoweeee/projects/rota/builds/cdd62653-be9b-44c2-b194-7169067125d7` |
| Live backend | `https://rota-api-nmg8.onrender.com` |
| Demo video | `<add link>` |
| LinkedIn post | `<add link>` |

## Docs

| Doc | Description |
| --- | --- |
| [`README.md`](../README.md) | Project overview, setup, env vars, billing/deploy notes, and demo placeholders. |
| [`docs/Rota-PRD.md`](Rota-PRD.md) | Product requirements and requirement IDs. |
| [`docs/ARCHITECTURE.md`](ARCHITECTURE.md) | System design, data flow, caching, sharding, queues, and diagrams. |
| [`docs/STATE.md`](STATE.md) | Where app data lives and why (TanStack Query, Zustand, SecureStore, AsyncStorage). |
| [`docs/SECURITY.md`](SECURITY.md) | Eight PRD threats, mitigations, proof locations, and known limits. |
| [`docs/SHARDING.md`](SHARDING.md) | Shard key, directory routing, hot-team handling, and harder queries. |
| [`docs/BILLING.md`](BILLING.md) | Plans, proration, webhook pipeline, lifecycle, reconciliation, and proof scripts. |
| [`docs/EVIDENCE.md`](EVIDENCE.md) | Requirement-by-requirement evidence table and honesty notes. |
| [`docs/perf/README.md`](perf/README.md) | Saved proof files, dates, and commands. |
| [`docs/LEARNING-LOG.md`](LEARNING-LOG.md) | Developer learning log (written by developer). |
| [`docs/decisions/`](decisions/) | Architecture/implementation decision records. |

## Tests

- Server tests: `cd server && npm test` (Vitest)
- App tests: `cd app && npm test` (Vitest)
- Full verification: `node scripts/verify.mjs` (from repo root)

## Load test

- Scripts: [`load-tests/feed-200vu.js`](../load-tests/feed-200vu.js), [`load-tests/run.ps1`](../load-tests/run.ps1)
- Report template: [`load-tests/REPORT.template.md`](../load-tests/REPORT.template.md)
- Saved proof index: [`docs/perf/README.md`](perf/README.md)

## Interview question map (PRD section 13)

| Question | Where the answer lives |
| --- | --- |
| Why cursor pagination instead of offset? | `docs/Rota-PRD.md` FEED-2/FEED-3; `server/src/modules/activity/feed.test.ts`; `server/src/modules/activity/repository.ts`; `docs/perf/feed-explain.md`; `docs/ARCHITECTURE.md` (feed/caching notes). |
| Staff calls delete-shift with Postman. What stops them? | `docs/Rota-PRD.md` RBAC-1; `server/src/middleware/teamRole.ts`; `server/src/modules/shifts/routes.ts`; `server/src/modules/teams/permissions.test.ts`; `docs/SECURITY.md` threat 3. |
| Access token is stolen. What can the attacker do and for how long? | `docs/Rota-PRD.md` AUTH-3/AUTH-4; `docs/SECURITY.md` threat 1 and known limits; `server/src/middleware/auth.ts`; `server/src/lib/tokens.ts`; `docs/decisions/0012-password-hashing-and-access-tokens.md`. |
| Team customer adds 3 seats with 12 days left in a 30-day period. Charge? | `docs/Rota-PRD.md` section 4.2 (360 cents); `server/src/modules/billing/proration.ts`; `server/src/modules/billing/proration.test.ts`; `docs/BILLING.md`. |
| Provider sends the same webhook three times. What happens? | `docs/Rota-PRD.md` BILL-4; `server/src/modules/billing/webhook.ts`; `server/src/modules/billing/worker.ts`; `server/src/modules/billing/webhook.test.ts`; `docs/BILLING.md`; `docs/SECURITY.md` threat 7/8. |
| Quiet hours changed offline on phone, then on tablet. Which wins? | `docs/Rota-PRD.md` SET-3; `docs/ARCHITECTURE.md` settings sync weakness; `server/src/modules/settings/service.ts`; `server/src/modules/settings/quietHours.test.ts`; `docs/SECURITY.md` does not cover this product conflict, see ARCHITECTURE. |
| Why `team_id` as shard key? When does it fail? | `docs/SHARDING.md`; `docs/decisions/0034-directory-based-sharding.md`; `server/src/db/shard.ts`; `server/src/db/shardDirectory.ts`. |
| Why send push from a job instead of the request? | `docs/Rota-PRD.md` PUSH-2; `server/src/modules/notifications/enqueue.ts`; `server/src/modules/notifications/service.ts`; `server/src/jobs/pushQueue.ts`; `docs/ARCHITECTURE.md` push pipeline. |

## Matinee

Evidence and project links will be added upon completion.

---

# Part 3: System Design

Evidence and project links will be added upon completion.

---

# Part 4: RAG Project

Evidence and project links will be added upon completion.
