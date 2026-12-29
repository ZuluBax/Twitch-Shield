# Security review: Twitch Shield

Last pass: 2026-12-29, against the 27-point `secure-by-default` standard and the ISO 27001 / SOC 2 / HIPAA framework skill.

**Scope today (Stage 1):** a Next.js demo dashboard with labelled fake data. No login, database, secrets, cookies, uploads, payments or Twitch connection, and it is not deployed. Most web checks are therefore N/A *for now* and become real in Stage 2 (Twitch login). Section "Stage gates" says what must hold before each stage goes live.

| # | Check | Status | Notes |
|---|---|---|---|
| 1 | Authentication | N/A (Stage 2) | No accounts yet. Stage 2: server-side sessions on every data route (`TECHNICAL_ARCHITECTURE.md` §6). |
| 2 | Hide API keys | OK | `.env.local` is git-ignored; `.env.example` has placeholders; no `NEXT_PUBLIC_` secrets. |
| 3 | Lock the database | N/A (Stage 2) | No database yet. Stage 2: Postgres reachable only by the app, never public. |
| 4 | Enforce HTTPS | N/A (not deployed) | Add HSTS when it is hosted. |
| 5 | Hash passwords | N/A | No passwords (Twitch OAuth). |
| 6 | Server-side validation | N/A (Stage 2) | No inputs yet; use zod schemas on every route. |
| 7 | Block XSS | OK | React escaping; no `dangerouslySetInnerHTML`. |
| 8 | Log suspicious activity | N/A (Stage 2) | Stage 2: log failed logins, forged webhooks, rate-limit hits. |
| 9 | Lock admin routes | N/A | No admin routes. |
| 10 | Parameterized queries | N/A (Stage 2) | Prisma only. |
| 11 | Env variables | OK | See 2. |
| 12 | Rate limiting | N/A (Stage 2) | Needed on login and API routes. |
| 13 | Restrict CORS | OK | No CORS headers configured. |
| 14 | Security headers | Partly | `nosniff`, `X-Frame-Options: DENY`, `frame-ancestors 'none'`, Referrer-Policy, Permissions-Policy, no `X-Powered-By` (`next.config.ts`, covered by e2e tests). **Open:** full nonce-based CSP in Stage 2. |
| 15 | Secure cookies | N/A (Stage 2) | `httpOnly`, `Secure`, `SameSite=Lax` planned. |
| 16 | CSRF protection | N/A (Stage 2) | OAuth `state` check and same-origin checks planned. |
| 17 | Expiring reset links | N/A | No passwords. |
| 18 | Upload limits | N/A | No uploads. |
| 19 | Verify prices | N/A | No payments yet; Stripe prices server-side when added. |
| 20 | Debug mode off | OK | Production build used for deploy; no source maps intended. |
| 21 | Update dependencies | **Fixed** | `npm audit`: 8 (1 critical `cross-spawn`, 7 moderate) in lint tooling, fixed with `npm audit fix`; now 0 (production and all). |
| 22 | Remove unused packages | Not checked | Run `npx depcheck` at the start of Stage 2. |
| 23 | Exposed files | OK | Next.js serves only `public/` and routes; `.env.local` is outside it. |
| 24 | Scan Git history | Not run | Run `gitleaks git` before the first push to GitHub (no remote content with secrets expected; 3 commits). |
| 25 | Revoke leaked keys | Not needed | Nothing has leaked. |
| 26 | Full security review | Done | This table (Stage 1 only). |
| 27 | Test + report | Done | See Verification. |

## Verification (2026-12-29)

- `npm audit`: 0 vulnerabilities after `npm audit fix`.
- `npm run typecheck`, `npm run lint`: passed. `npm test`: 36 passed.
- Not run today: `npm run test:e2e` (headers and accessibility scans were last run 2026-11-11), `gitleaks`, `depcheck`.

## Stage gates (must be true before the stage goes live)

- **Stage 2 (Twitch login):** all of checks 1, 3, 6, 8, 10, 12, 15, 16 implemented and tested first (tests that one user cannot read another's channel); tokens AES-256-GCM encrypted, key in env; disconnect revokes at Twitch and deletes locally; nonce-based CSP loaded in a real browser; HSTS; session expiry and logout; audit-log table; backups with a dated restore test; incident plan contact in the privacy notice; vendor choices recorded with SOC 2 / ISO status and a signed data-processing agreement; MFA on hosting, database, Twitch developer and domain accounts.
- **Stage 3 (chat monitoring):** DPIA first; webhook signature + replay + timestamp checks; per-channel data separation tested; retention periods enforced by code; deletion path for a channel and for a viewer; chat data never in logs; encryption of the database at rest.
- **Stage 4 (moderation actions):** every action in the audit log (who, what, when, why); manual approval is the default; rate-limit handling; appeal route.
- **Stage 5 (shared intelligence):** stays blocked until the Twitch Developer Agreement review and UK GDPR assessment are done.

## Framework alignment (ISO 27001 / SOC 2 / HIPAA), first pass 2026-12-29

Built to align with ISO 27001, SOC 2 and HIPAA controls. **Not certified or audited.** HIPAA does not apply (no health data). Policies: `docs/SECURITY_POLICIES.md`. Dated proof: `docs/evidence/`.

| # | Control | Status | Evidence / notes |
|---|---|---|---|
| 1 | Least privilege and roles | Open (Stage 2) | Minimum Twitch scopes per feature (CLAUDE.md rule), per-user channel scoping. |
| 2 | Multi-factor authentication | Open: needs the user | Twitch developer, GitHub, hosting, domain. |
| 3 | Session timeout | Open (Stage 2) | Expiring opaque sessions designed. |
| 4 | Access reviews | Open: needs the user | Start when Stage 2 hosting exists. |
| 5 | Unique IDs / traceability | Open (Stage 2/4) | Per-user accounts; audit log required in Stage 4. |
| 6 | Data classification | Partly | Tokens = secret; chatter data = personal data (UK GDPR). Formalise in the DPIA. |
| 7 | Encryption in transit / at rest | Open (Stage 2) | TLS and AES-256-GCM tokens designed, not built. |
| 8 | Minimum necessary | Partly | Design rule: minimum scopes and data; demo data labelled. |
| 9 | Retention and deletion | Open (Stage 3) | Retention limits required before Stage 3 (COMPLIANCE.md). |
| 10 | Backups and restore tests | N/A today | Required with the Stage 2 database. |
| 11 | Change control | Partly | Git, 36 unit and 32 e2e tests, lint, typecheck; no CI or remote yet (PROJECT_STATUS TODO). |
| 12 | Audit logging | Open (Stage 4) | Required by CLAUDE.md for automatic actions. |
| 13 | Monitoring and alerting | N/A today | Required at launch. |
| 14 | Vulnerability management | OK | 0 vulnerabilities today. |
| 15 | Incident response plan | Done | `docs/SECURITY_POLICIES.md` section 6. |
| 16 | Continuity / disaster recovery | N/A today | Define with Stage 2 hosting. |
| 17 | Clean builds | OK | `package-lock.json`. |
| 18 | Risk register | Done | Below. |
| 19 | Vendor review | Open (Stage 2) | Hosting, database, Twitch; record SOC 2 / ISO status and DPA. |
| 20 | Asset inventory | Partly | Repo and Twitch developer app (not yet created). |
| 21 | Written policies | Done | `docs/SECURITY_POLICIES.md`. |
| 22 | Device hygiene | Open: needs the user | Disk encryption, screen lock. |
| 23 | Physical | N/A | No own hardware. |

### Risk register (reviewed 2026-12-29, next review 2027-06-29 or at Stage 2 start)

| Risk | Likelihood | Impact | Control | Status |
|---|---|---|---|---|
| Twitch tokens stolen once stored | Medium (later) | High | Encrypted at rest, server-only, revoke on disconnect | Open (Stage 2) |
| One channel reads another's data | Medium (later) | High | Per-user scoping plus tests | Open (Stage 2) |
| Chatter data processed unlawfully | Medium (later) | High | DPIA before Stage 3, retention limits, solicitor items | Open (Stage 3 gate) |
| Wrong automatic bans harm viewers | Medium (later) | High | Manual default, audit log, appeals | Open (Stage 4 gate) |
| Name conflicts with Twitch's brand rules | Medium | Medium | Rename before public launch | Open |
