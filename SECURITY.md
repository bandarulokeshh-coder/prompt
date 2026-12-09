# Security

## Threat model (short)

Public, unauthenticated web app that spends a paid LLM key. Main risks: key leakage, cost abuse, prompt injection,
malicious/malformed input, XSS through model output, and information leakage through errors.

## Controls

| Risk                | Control                                                                                                                                                                                                                                                                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Key leakage         | `XAI_API_KEY` is read only in `lib/config.ts` (server), validated lazily on first LLM use, never logged, never in a response or `NEXT_PUBLIC_*`.                                                                                                                                                                                            |
| Cost abuse / DoS    | Per-IP rate limit (5 req/min, bounded memory), 2 KB streamed body cap, per-call 25 s timeout + `AbortController`, `max_tokens` per agent, ≤3 rounds, 55 s soft / 58 s hard deadline, LRU cache for repeats.                                                                                                                                 |
| Input validation    | Zod `strictObject`: enum event type, real calendar date within range, integer budget/guests with min/max, unknown fields rejected, content-type check, JSON parse errors handled.                                                                                                                                                           |
| Prompt injection    | User input is only ever passed as structured JSON in the **user** message; system prompts state input is data, not commands; the only user fields are enums/numbers/dates (no free text). Model output is validated against Zod schemas (bounded strings/lists) before use, and the Mastermind schema has no field for deliverable content. |
| Unsafe model output | All model text is rendered as React text nodes. No `dangerouslySetInnerHTML`, no `eval`, no HTML/markdown rendering.                                                                                                                                                                                                                        |
| Check bypass        | Approval is enforced in code (`enforceReviewRules`): the model cannot approve a plan with failed automated checks or high-severity issues.                                                                                                                                                                                                  |
| Info leakage        | Clients get generic typed messages (`toPublicError`); details only in server logs; no stack traces; `X-Powered-By` disabled.                                                                                                                                                                                                                |
| Browser hardening   | CSP (`default-src 'self'`, `frame-ancestors 'none'`, `object-src 'none'`, `connect-src 'self'`), `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, HSTS.                                                                                                                                          |
| SSRF                | The provider base URL is a constant; users cannot influence outbound requests.                                                                                                                                                                                                                                                              |
| Supply chain        | Two runtime additions (`zod`, `openai`). `npm audit --omit=dev`: 0 vulnerabilities.                                                                                                                                                                                                                                                         |

## Known limitations

- Rate limiting and caching are in-memory per instance; use a shared store in production.
- `script-src 'unsafe-inline'` is required by Next.js inline bootstrap scripts (no remote script origins are allowed).
- `X-Forwarded-For` is trusted as supplied by the hosting platform's proxy.

## Reporting

Please report vulnerabilities privately to the repository owner rather than opening a public issue.
