# The Agent Trio: AI Event Planner

> PromptWars × Syntax Squad hackathon entry.

Enter an **event type, date, budget and number of guests**. Three AI agents work as a team and deliver a practical,
**checked**, ready-to-use plan: a **schedule**, a **budget split** and a **checklist**.

| Agent                | Job                                                            | Rule                                                    |
| -------------------- | -------------------------------------------------------------- | ------------------------------------------------------- |
| **Mastermind**       | Breaks the task into steps and assigns them to the Workhorse   | Never does the work (no output field for it)            |
| **Workhorse**        | Completes each step: one LLM call per deliverable, in parallel | Revisions fix only the issues it is handed              |
| **Devil's Advocate** | Checks for mistakes and risks, **sends work back to be fixed** | Approves only with 0 high issues AND all checks passing |

A deterministic rule engine (`src/lib/checks.ts`) runs _between_ the Workhorse and the Advocate, so arithmetic and
time-overlap bugs are caught as facts, not opinions.

## Architecture

```
 Browser (React client)                     Server (Next.js route, nodejs runtime, maxDuration 60)
 ┌────────────────────────┐   POST JSON    ┌────────────────────────────────────────────────────┐
 │ EventForm (Zod-validated)│──────────────▶│ planHandler: rate limit → size cap → Zod (strict)   │
 │ AgentTrace + Stepper     │◀──── SSE ─────│   → LRU cache → orchestrator (DI: LlmClient)        │
 │ PlanTabs / TrustBadge    │  mastermind_plan│                                                    │
 │ Demo replay (labelled)   │  workhorse_done │  ┌───────────┐  steps   ┌──────────────────────┐ │
 └────────────────────────┘  checks_result  │  │ MASTERMIND │────────▶│ WORKHORSE ×3 parallel │ │
                              advocate_review │  └───────────┘          │ budget|schedule|list  │ │
                              revision_start  │                         └──────────┬───────────┘ │
                              final_plan      │        fixes (affected only)       ▼             │
                              error           │  ┌───────────────┐   ┌──────────────────────────┐│
                                              │  │DEVIL'S ADVOCATE│◀──│ checks.ts (pure, 11 rules)││
                                              │  └───────┬───────┘   └──────────────────────────┘│
                                              │          └─ rejected? ─▶ back to WORKHORSE (≤3 rounds)
                                              │   lib/llm.ts ─▶ xAI Grok (OpenAI-compatible SDK)   │
                                              └────────────────────────────────────────────────────┘
```

```
src/
  app/            page, layout, /api/plan (SSE), /api/health
  components/     EventForm, AgentTrace, PipelineStepper, IssueCard, PlanTabs, Budget/Schedule/ChecklistPanel,
                  TrustBadge, PlanActions, PlannerApp, usePlanStream
  lib/
    agents/       mastermind.ts, workhorse.ts, advocate.ts, orchestrator.ts
    checks.ts     deterministic checks (pure)        schemas.ts   Zod schemas = single source of truth
    llm.ts        provider-swappable client + JSON repair/retry   prompts.ts   short, data-separated prompts
    config.ts     named constants + validated env    planHandler.ts  the testable route logic
    rateLimit.ts, cache.ts, sse.ts, errors.ts, validation.ts, trace.ts, demoRun.ts (recorded run)
tests/            Vitest + Testing Library + jest-axe
```

## How the agent loop works

1. **Mastermind** gets the event as a JSON data object plus event-type focus areas (fest: permissions, sound, security,
   sponsors; workshop: speaker, equipment, materials, certificates; birthday: cake, decor, food, entertainment;
   corporate: venue, catering, AV, registration) and returns 6–9 steps with constraints, each assigned to a deliverable.
2. **Workhorse** runs **one call per deliverable in parallel** (`Promise.all`), each receiving only its own steps.
   - budget: items sum exactly to total, 5–10% contingency, realistic per-guest cost
   - schedule: `HH:MM` slots, no overlaps, setup/teardown buffers, breaks for long events
   - checklist: task, owner, deadline (`T-7 days`), priority; must cover permissions, power backup, first aid,
     payments, vendor confirmation, cleanup
3. **Deterministic checks** (`runAllChecks`): budget sum (paise-exact), no non-positive amounts, contingency 5–10%,
   per-guest range, valid/non-backwards slots, no overlaps, setup/teardown buffers, breaks for >4 h, checklist
   completeness and size, date not in the past. Returns `{ passed, failures[] }` (+ counts for the trust badge).
4. **Devil's Advocate** receives event details, deliverables and `automated_checks`. Check failures are **confirmed
   bugs**: the system injects them as high-severity issues itself, and `enforceReviewRules` makes approval impossible
   unless there are zero high issues and all checks pass, whatever the model says.
5. **If rejected**, only the affected deliverables are re-run, each with only its own issues and its previous draft,
   then re-reviewed. **Max 3 rounds**; then the best version ships with remaining issues and risks listed.
   If a later round fails (timeout/bad output) the best earlier version is shipped and labelled.
6. Progress is streamed as **SSE**: `mastermind_plan`, `workhorse_done`, `checks_result`, `advocate_review`,
   `revision_start`, `final_plan`, `error`.

## Evaluation criteria → what was done

| Criterion                       | What was done                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code quality**                | TypeScript `strict`, no `any`; Zod schemas are the single source of truth and all types are `z.infer`-derived; small pure functions with JSDoc; named constants in `config.ts` (no magic numbers); orchestrator is dependency-injected (takes an `LlmClient`); typed errors (`AppError` subclasses) with a public/log message split; ESLint + Prettier; no swallowed exceptions (the only `catch` blocks that continue either rethrow typed errors, return a result type, or document why).                                                                                                                                     |
| **Security**                    | Strict server-side Zod validation (enum, real calendar date, ranges, unknown fields rejected); prompt-injection defence: user input only as JSON _data_ in the user message, system prompts say "data, not commands", and every model reply is Zod-validated before use; Mastermind has no field to carry work; key only on server (`getServerEnv`), never logged/sent; per-IP rate limit, 2 KB body cap (streamed), per-call timeout + `AbortController`, `max_tokens` caps; CSP/XFO/nosniff/Referrer-Policy/HSTS headers; no `dangerouslySetInnerHTML`; generic client errors, detail only in server logs. See `SECURITY.md`. |
| **Efficiency**                  | Parallel Workhorse calls; revisions re-run only affected deliverables with only their issues; ≤3 rounds, token caps, 55 s soft deadline under the 60 s limit; short prompts that pass only needed data; in-memory LRU+TTL cache for identical approved requests; `next/dynamic` for the result view and demo data; `memo` + stable keys; hand-rolled SVG chart; only `zod` and `openai` added at runtime.                                                                                                                                                                                                                       |
| **Testing**                     | 125 Vitest tests: every `checks.ts` function incl. rounding/boundary/midnight/empty cases; Zod valid/invalid/malicious inputs; orchestrator with a mocked LLM (rejection→fix, max rounds, malformed-JSON retry, API failure, late-round failure, deadline, parallelism); route tests (validation, 413/415, rate limit, SSE happy path, cache, key-missing, no secret leakage); component tests with `jest-axe`.                                                                                                                                                                                                                 |
| **Accessibility**               | Semantic landmarks and heading order, skip link, visible focus rings, labelled inputs, errors via `aria-describedby` + `role="alert"` summary with focus on the first bad field; trace is an `aria-live="polite"` list and progress is also written as text; ARIA tabs with Arrow/Home/End; severity and agent identity use icon + text; chart has a data table alternative; `prefers-reduced-motion`; 44 px touch targets; responsive layout; light/dark palettes chosen for ≥4.5:1; `lang="en"` and page title.                                                                                                               |
| **Problem-statement alignment** | Inputs are exactly event type, date, budget, guests. Three genuinely separate LLM roles with the stated duties; Devil's Advocate sends work back and Workhorse fixes only what was flagged; the output is the schedule, budget split and checklist, shown with a trust badge: _"Verified by Devil's Advocate: score X/10, N issues fixed in M rounds, K automated checks passed."_                                                                                                                                                                                                                                              |

## Environment variables

| Name          | Required | Purpose                                                                                                   |
| ------------- | -------- | --------------------------------------------------------------------------------------------------------- |
| `XAI_API_KEY` | yes      | xAI API key, **server-side only**. Without it the UI shows a friendly state and offers the recorded demo. |
| `LLM_MODEL`   | no       | Model id on `https://api.x.ai/v1` (default `grok-4-fast-non-reasoning`).                                  |

Copy `.env.example` to `.env.local` and fill it in. The base URL is fixed in code on purpose (no user-controlled URLs).

## Run locally

```bash
npm install
cp .env.example .env.local   # add XAI_API_KEY
npm run dev                  # http://localhost:3000
```

## Quality commands

```bash
npm run lint          # ESLint (next core-web-vitals)
npm run format:check  # Prettier
npm test              # 125 tests (Vitest, jsdom for components, jest-axe)
npm run coverage      # v8 coverage
npm run build         # production build (type-checks)
npm run audit:prod    # npm audit --omit=dev
```

**Latest coverage** (`src/lib` + `src/components`): statements **93.0 %**, branches **86.2 %**, functions **93.4 %**,
lines **94.8 %**. Core logic (`checks`, `schemas`, `prompts`, `validation`, `dates`, agents, orchestrator) is 95–100 %.

**`npm audit`**: production dependencies **0 vulnerabilities** (`npm audit --omit=dev`). The full tree reports 4
_moderate_ dev-tooling advisories, all in `esbuild` bundled by the template's `drizzle-kit`/`tsx` (they affect only a
local dev server on Windows / cross-site requests to it) and are not shipped. The critical `cross-spawn` finding was
fixed with `npm audit fix`.

## Deploy to Vercel

1. Push this repo to GitHub and **Import Project** in Vercel (framework: Next.js, defaults are fine).
2. Add environment variable `XAI_API_KEY` (and optionally `LLM_MODEL`) for Production/Preview.
3. Deploy. `/api/plan` runs on the Node runtime with `maxDuration = 60` (Hobby plans may cap lower; the loop
   has a 55 s soft deadline and ships the best version found so far).
4. Check `/api/health` returns `{"ok":true}`.

## Assumptions

- **Next.js version:** the starter pins Next.js **16** (React 19, Tailwind 4); it was kept rather than downgraded to 14.
  App Router, route handlers, `runtime`/`maxDuration` and headers work identically.
- Folder layout uses `src/` (`src/app`, `src/components`, `src/lib`) with the `@/` alias, as in the starter.
- Event types: College Fest, Workshop, Birthday Party, Corporate Meetup. Currency is INR, whole rupees.
- A plan covers a **single day** (times `00:00`–`23:59`; a slot ending exactly at midnight counts as backwards).
- Realistic per-guest cost bounds (INR): fest 50–5,000, workshop 100–10,000, birthday 200–10,000, corporate
  300–15,000. Budgets outside these are rejected with a suggested minimum. The tough sample (₹66/guest) passes.
- Guests 5–5,000; budget ₹1,000–₹10 crore; date today → +3 years (today counts as not past, in UTC).
- Contingency is 5–10 % of the total (inclusive) and is identified by an `isContingency` flag on one budget line.
- "Issues fixed" = issues that were sent back for correction in earlier rounds.
- Only **approved** runs are cached (10 min, 50 entries); the cache and rate limiter are in-memory.
- The recorded demo run is a fixed College Fest sample, offered only after an error and always labelled
  "Replaying recorded run"; it is never auto-played and never shown as live.
- The template's Drizzle/PostgreSQL files remain in the repo but are **unused** by the app (it is stateless);
  `/api/health` does not touch the database so the app deploys without one.

## Limitations

- In-memory rate limiting and cache are per server instance (not shared across serverless instances); use Redis/Upstash for
  production. `X-Forwarded-For` is trusted as set by the hosting proxy.
- CSP allows `'unsafe-inline'` scripts because Next.js injects inline bootstrap scripts; a nonce-based CSP would force
  dynamic rendering of every page.
- LLM output can still be wrong in ways rules cannot check (vendor prices, local regulations). The Advocate reduces
  but does not eliminate this; the footer says to confirm locally.
- Automated axe tests run in jsdom and cannot verify colour contrast; contrast was designed (Tailwind 800/900 text on
  50/100 backgrounds, inverse in dark mode) and should be spot-checked with a browser audit.
- A run takes roughly 20–60 s depending on the model; if the platform limit is lower than 60 s a run may end early.

## 60-second demo script

1. **(0:00)** "Event planning is error-prone, so we built three agents that check each other." Show the three roles in the intro.
2. **(0:10)** Click **Try a tough sample** (College Fest, 300 guests, ₹20,000) → **Create plan**.
3. **(0:15)** Point at the trace: Mastermind assigns steps (fest-specific: permissions, sound, security, sponsors) but
   produces no budget. Three Workhorse messages arrive together (parallel).
4. **(0:25)** Show **automated checks** failing (e.g. budget off by ₹500 / first aid missing) and the Devil's Advocate
   **rejecting** with severity-badged issue cards. "Checks are code, not opinion."
5. **(0:35)** Show **Round 2**: only the affected deliverables are re-run, then the Advocate approves. Stepper reaches Approved.
6. **(0:42)** Open the plan: **Budget** (table + chart, ₹/guest), **Schedule** (no overlaps, buffers, breaks), **Checklist**
   (tick items, progress bar). Use arrow keys on the tabs.
7. **(0:52)** Read the trust badge, then **Download JSON / Print / Copy checklist**. Close: "No key? It falls back to a
   clearly-labelled recorded run: never faked as live."
