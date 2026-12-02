# christianityapparently.com — state

Updated 2026-12-01 [Claude]. Public file: no private context here (that lives in the private ops repo). Replace, don't append. Check `git log --oneline -10` too.

**Production:** `main` → Cloudflare Workers (`./dist` only). Last production change: 2026-11-23 (`8ea1cdb`, deployment docs); last site change 2026-11-06 (homepage favicon, PR #36).
**Who has what:** nobody.

## Open
- Issue #16 (confusing wording) is still open; PR #17 (`fix/issue-16-clear-faith-wording`) was merged. Sean to confirm and close.
- The `site-rebuild` branch holds one unmerged tooling commit (`010248c`, image self-hosting script); keep or drop is Sean's call.
- `.github/workflows/verify-self-host-images.yml` only triggers on the merged `self-host-images` branch and can be deleted (docs/DEPLOYMENT.md).
- Many merged branches are queued for cleanup (list kept in the private shared-mind audit).

## Where things are
Rules: [AGENTS.md](AGENTS.md) · build and deploy: [README.md](README.md), [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) · project decisions and handoffs: private `christianity-apparently-ops`.
