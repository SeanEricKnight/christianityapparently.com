# AGENTS.md — christianityapparently.com

> **Keep token use to a minimum.** Read only what the task needs, short outputs, no recaps. Never trade away correctness, safety or required checks.

Public production website for "Christianity, apparently." (a personal hobby site). Shared by Claude, ChatGPT/Codex and assistants Sean authorizes. Full pre-2026-12-01 wording: [docs/AGENTS-full-2026-12-01.md](docs/AGENTS-full-2026-12-01.md).

## Start
1. [STATE.md](STATE.md), then `git log --oneline -10`; claim the work in STATE.md "Who has what"; update STATE.md when what's live or open changes.
2. Then as needed: `README.md` (generators), `docs/DEPLOYMENT.md`, `wrangler.jsonc`.
3. Project rules, decisions and handoffs live in the private `SeanEricKnight/christianity-apparently-ops` (README = approved protocol, incl. effort, design, source-quality and editorial-scope rules). Follow it; it governs this repo.

## Boundaries
- This repo: site source, generated pages, assets, tests, public-safe docs. Never add secrets, credentials, account IDs, unpublished sensitive drafts or private-repo content. Don't copy Google Docs into deployable files.
- `main` deploys to Cloudflare Workers from `./dist`. The live Cloudflare dashboard is authoritative for live settings. Merge, CI success and live deployment are three different facts.

## Engineering
- Never hand-edit generated headers or question pages; use the generators in README.md.
- Required: `npm run check` and `npm run check:dist` (check fails on uncommitted changes; commit first). Optional only: `npm run test:browser` (not required, Sean 2026-10-21); never block on it. Record the exact commit tested; don't weaken checks to go green.
- Track work in GitHub Issues/PRs; put doc changes in the same PR as the behavior change; update docs in place.

## Authorization (Sean, 2026-10-21)
Act independently within approved scope. Pre-approved: investigation, tests, docs, branches, fixes, PRs. **Ask Sean first:** merging to `main`, production deploys/config, security/privacy/secrets/exposure, sensitive or unapproved editorial publishing, `CONTEXT.md`/identity, major strategy or cost. A passing PR is not permission to merge.

## Short form of the ops rules
- Hobby site: fix what visitors would notice; timebox (one investigation or two failed attempts, then reassess); don't chase pixel noise; never skip real security, privacy, licensing, accessibility or broken-function issues.
- Design: if it doesn't help visitors understand, navigate or investigate, it probably doesn't belong.
- Sources: Britannica-calibre, claim-specific, no donation-first or marketing pages.
- Scope: Christianity's foundational truth claims; no culture-war or political hot takes in new pitches.
