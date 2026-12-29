# 2026-12-29: framework baseline (ISO 27001 / SOC 2 / HIPAA alignment)

Done by Claude Code for the owner. First pass; nothing was backdated.

## Checked
- `npm audit`: 8 findings (7 moderate, 1 critical in `cross-spawn`, all in lint tooling) fixed with `npm audit fix` (lockfile only): now 0 vulnerabilities.
- `npm run typecheck`: passed. `npm run lint`: passed. `npm test`: 4 files, 36 tests passed.
- `.env.local` is git-ignored; it holds placeholders or unused Stage 2 values (not read or printed).

## Changed
- `package-lock.json`, new `docs/SECURITY.md`, `docs/SECURITY_POLICIES.md`. Nothing deployed (Stage 1 is not live).

## Not verified
- End-to-end browser tests (`npm run test:e2e`) were not re-run today.
- MFA, device encryption, vendor status.
