# Legal and accessibility review: Twitch Shield (working title)

Last pass: 2026-12-08, against the 24-point `legal-and-accessible` standard.

**Scope:** Stage 1 only. This is a dashboard with demo data. It has no login and no real data, and it isn't
online anywhere; the GitHub repo is public. Most checks don't apply *yet*. They become requirements as
later stages add Twitch login (Stage 2), chat monitoring (Stage 3), moderation actions (Stage 4) and
shared intelligence (Stage 5). This review records what exists now and what each stage must do before
it goes live. UK law first. *This is a careful check, not legal advice.* Items marked **Needs
solicitor** should be put to one before public launch.

## Checks against what exists now (Stage 1)

| # | Check | Status | Notes |
|---|---|---|---|
| 1–3 | Privacy, terms, cookie pages | N/A yet | Nothing collected, no cookies, not public. Required before Stage 2 (see gates). |
| 4 | Cookie consent | N/A yet | No cookies set. The planned session and OAuth `state` cookies are strictly necessary, so no banner is needed **as long as no analytics or tracking is added**. |
| 5 | Refund policy | N/A yet | Free. Required if it ever charges (see "If it charges money"). |
| 6–7 | Form consent, minimal data | OK (by design) | No forms. The architecture already minimises data: `user:read:email` is deliberately not requested, and scopes are asked for one feature at a time. |
| 8–9 | Analytics, embeds | OK | None. Fonts are bundled at build time (next/font), so nothing loads from Google at runtime. |
| 10 | ICO fee | Not yet | No personal data is processed yet. The ICO's self-check says no fee is due before trading starts; **retake it at Stage 2** (real users' data) and again when it starts trading. |
| 11–16 | Accessibility | OK | Playwright and axe found WCAG 2.2 AA clean on all 5 pages, desktop and mobile: 31 passed, 1 skipped (mobile-only test on desktop), run 2026-12-08. No sideways scroll. Skip link, keyboard menu with Escape. Manual NVDA pass still open. |
| 17 | Fake reviews | OK | None. Demo records use obviously fake `demo_` usernames and are labelled "Demo data" on screen. |
| 18 | Unsupported claims | OK now; watch at launch | The UI copy is careful: "Being listed here is not proof of wrongdoing. Review each one before acting." **Marketing must not claim to stop viewbots.** Silent viewbots are invisible to the Twitch API (TECHNICAL_ARCHITECTURE §5.2). No "% of bots blocked" figures without measured evidence. |
| 19 | Business details | N/A yet | Required once it's offered as a service (see gates). |
| 20 | Copyright | Open | Check that no Twitch logo or Glitch mark is used in the UI or icons, and record icon/font sources before launch. |
| 21 | Local laws | See gates | The main risks are UK GDPR (Stages 3–5), automated decisions (Stage 4) and the trade mark. |
| 22 | Outside the UK | Decide at launch | Twitch is global. If it's offered to EU streamers: EU GDPR (probably an EU representative, Art. 27). If US: state privacy laws. **Needs solicitor** before marketing abroad. |
| 23 | Other legal risk | See gates | Defamation (calling real people "bots"), Twitch Developer Agreement, and "Twitch" in the product name. |
| 24 | Keep current | Set up | This file plus the gate list in PROJECT_STATUS.md. |

## Launch gates: what each stage must have before going live

### Before Stage 2 goes live (Twitch login, accounts, sessions)
- **Final product name.** Twitch's brand guidelines restrict "Twitch" in third-party product names. Pick the name before any public page, domain or marketing. Search the UK IPO register for it.
- **Privacy notice** covering streamers and moderators: Twitch user ID, display name, avatar, encrypted OAuth tokens, session cookie, audit log, any IP addresses in rate-limit or security logs. It must also give the lawful basis (contract for account holders), processors (host, database), retention, rights and complaints (you first, then the ICO).
- **Terms of service:** accounts, acceptable use, the streamer's responsibility for moderation decisions, availability, liability (can't exclude what the law forbids), and ending the service (disconnect revokes tokens).
- **Cookie section** listing the session and OAuth state cookies (strictly necessary). No banner while there are no analytics.
- **Business details** in the footer once offered to the public: name, geographic address (a virtual business address is fine), contact email. Company details if it's run through a limited company.
- **ICO fee:** retake the self-assessment.
- Run `secure-by-default` (already planned) and this checklist again.

### Before Stage 3 goes live (reading chat, scoring chatters)
This is where the big privacy obligations start, not just at Stage 5. Chatters never sign up to Twitch Shield, but their usernames, messages and risk scores are their personal data.
- **DPIA (data protection impact assessment), written before launch.** The ICO lists "invisible processing" (data not obtained from the person, who isn't told directly) as likely high risk. Behaviour scoring is profiling. Twitch allows users from age 13, so some chatters are children.
- **Controller or processor?** Decide whether Twitch Shield processes chat on each streamer's behalf (processor, with a data processing agreement in the terms) or decides for itself what to do with it (controller). This changes who is responsible for what. **Needs solicitor.**
- **Lawful basis:** probably legitimate interests (keeping chat safe), with a written balancing test.
- **Telling chatters:** a public privacy notice written for chatters (UK GDPR Art. 14). It explains what's processed, how flags work, how long data is kept, and how to see or challenge data about them.
- **Retention limits:** for example, delete raw chat messages after a short fixed period and keep only what's needed for evidence.
- **Twitch Developer Services Agreement:** read it in full and check that storing chat data is allowed, and for how long.
- **Children:** design to the ICO Children's code standards where they apply, e.g. minimal data and no public profiling.

### Before Stage 4 goes live (bans and timeouts, including automatic ones)
- Automatic bans and timeouts are decisions made by software about people's access to a chat. The ICO lists this kind of automated "denial of service" as likely high risk, so **extend the DPIA**.
- The UK rules on automated decisions were rewritten by the Data (Use and Access) Act 2025 (Articles 22A–22D, in force since 5 February 2026). For any decision that counts as "significant", people must be told that automated decision-making is used, and must be able to make representations, get a human to look at it, and contest it. Whether a channel chat ban is "significant" is unclear. **Needs solicitor**, but build the safeguards anyway:
  - keep manual approval as the default (already decided);
  - give a route for a banned chatter to appeal to the streamer, with the evidence;
  - record every automatic action in the audit log (already planned).
- Never present a flag as a verdict. Always show evidence and confidence (already a design rule).

### Before Stage 5 (shared intelligence across channels)
Already blocked in TECHNICAL_ARCHITECTURE §5.7–5.8: Twitch's written agreement, a full DPIA, contest and subject-access handling, and defamation risk. **Needs solicitor.**

### If it ever charges money
- Terms of sale. Streamers may be **consumers**, not businesses, so consumer law applies: a 14-day cancellation right for digital services, with the required "you lose it once the service starts" consent if used. Prices shown including VAT, with no hidden fees (DMCC Act).
- Subscription rules under the DMCC Act are being brought in in stages; check gov.uk before launch.
- Payments via a provider such as Stripe (never store card data); prices set on the server.
- Retake the ICO fee self-assessment (trading starts).

## Data inventory (Stage 1)
No personal data, no cookies, no browser storage, no third-party requests. Demo data is fictional (`demo_` usernames).

## Verification (2026-12-08)
- `npm ci`, `npm run typecheck`, `npm run lint`: clean.
- `npm test`: 36 passed (4 files).
- `npx playwright test`: 31 passed, 1 skipped. This includes axe WCAG 2.2 AA scans of all 5 pages on desktop and mobile, sideways-scroll checks, demo labelling and locked settings.
- `npm audit --omit=dev`: 0 vulnerabilities.
- Source scan for risky marketing words ("best", "100%", "guaranteed", "trusted by", reviews or testimonials): none found.
- **Not verified:** no screen-reader pass (NVDA). There's no live deployment to probe.

## Sources checked (2026-12-08)
- ICO: examples of processing likely to result in high risk (DPIA list: invisible processing; denial of service based on automated decisions).
- legislation.gov.uk and gov.uk: Data (Use and Access) Act 2025 s.80 (new UK GDPR Arts 22A–22D, in force 5 Feb 2026).
- ICO: data protection fee self-assessment (user ran it: no fee before trading).
- CMA fake reviews guidance; DMCC Act consumer rules (from 6 April 2025).
