# Agent instructions — ChristianityApparently.com

> **Keep token use to a minimum.** Read only what the task needs (search before opening big files), keep outputs short, no recaps or narration. Never trade away correctness, safety or required checks to save tokens.

This is the **public, production website repository**. These instructions apply to Claude, ChatGPT, Codex and other coding agents.

## Before changes
0. Read [STATE.md](../STATE.md) and `git log --oneline -10`; claim the work in STATE.md "Who has what" before editing. Update STATE.md when you change what is live or open.
1. Read `README.md`, `docs/DEPLOYMENT.md`, `wrangler.jsonc`, relevant existing documentation, code, tests, and recent GitHub changes. Do not redo an investigation when a verified record exists.
2. For cross-agent work, read the **private** `SeanEricKnight/christianity-apparently-ops` repository's `README.md`, `HANDOFF.md`, `CURRENT.md`, `DECISIONS.md`, and `CONTEXT.md` when access is granted. Its existing October 2026 coordination protocol remains authoritative for project handoffs.
3. Consult existing Google Docs/Sheets for editorial research, channel guidance, audit reports and previously recorded verification before assuming information is missing. Treat source dates and verification scope seriously.
4. Cloudflare Workers currently hosts the website; `wrangler.jsonc` and `docs/DEPLOYMENT.md` describe repository deployment configuration. The **live Cloudflare dashboard** is authoritative for live settings. Distinguish repository merge, CI success and production deployment.

## Repositories and information boundaries
- This public repository: site source, generated pages, assets, tests, public-safe operational docs and development instructions.
- Private `SeanEricKnight/christianity-apparently-ops`: decisions, internal context, cross-model handoffs, confidential operational notes, private research and planning.
- Private `SeanEricKnight/christianity-apparently-analytics`: analytics collector code and data.
- Google Docs/Sheets: source manuscripts, editorial working drafts, research, audit records and trackers where appropriate.
- Never move secrets, credentials, internal account identifiers, unpublished sensitive-topic drafts, or private-repo content into this public site. Do not copy Google Docs into deployable files just because they exist.

## Engineering discipline
- Do not hand-edit generated headers/question-page output; follow the canonical generators described in `README.md`.
- Run `npm run check` and `npm run check:dist` for site changes. The browser suite (`npm run test:browser`) and its Linux GitHub Actions run are **optional, not required** (owner decision, 2026-10-21; see `docs/DEPLOYMENT.md`): run it locally only when a change touches the header, layout or JavaScript, and never block work on it. Record the **exact commit** tested and failures; never re-label an earlier commit's result as current. Do not weaken checks to make a failing build look green.
- Track actionable work in GitHub Issues and PRs. Include documentation changes in the same PR as consequential hosting, architecture, deployment, or site behavior changes.
- Preserve existing docs and update them in place rather than creating competing sources of truth.
- Changes to production deployment, sensitive editorial content, or private/public exposure need the owner's authorization. Merging code alone does not prove the live deployment succeeded.

## For Claude
A dated handoff from ChatGPT is in the private ops repo at `handoffs/2026-10-21-website-documentation-workflow-to-claude.md`. Read it and the ops `HANDOFF.md` index. The GitHub coordination architecture was already approved in early October 2026; **continue it, don't replace it**.

## Value-of-work and token discipline (owner-approved, 2026-10-21)

Protect the owner's time, token budget, and actual outcomes. **Do not optimize for a green test dashboard at any cost.** Before expanding a task, assess: What user-visible failure or material risk does this prevent? How likely/severe is it? What is the cheapest reliable check? What is the stopping rule?

- **Priority:** security, privacy, data loss, broken production, failed deployments, accessibility, incorrect content, and user-visible defects first. Cosmetic differences and infrastructure polish are lower priority unless the owner expressly requests them.
- **Proportionality:** a failing test is evidence to investigate, not automatically a broken product. Classify real defect vs test fragility vs unknown; inspect failure context before rewriting code. Keep substantive tests strong; tune overly sensitive assertions based on evidence, not to hide defects.
- **Timebox:** after one focused investigation or two unsuccessful attempts, reassess cost/benefit. If impact is minor, document it, propose a proportionate follow-up, and move on. Escalate only if materially justified.
- **Lean execution:** read existing GitHub/Google Docs evidence first; batch independent checks; avoid repeating full test suites unnecessarily; prefer targeted checks then one final comprehensive run when warranted; record concise facts and direct links instead of lengthy transcripts.
- **No unbounded rabbit holes:** avoid speculative rewrites, repeated tool calls for marginal certainty, and chasing imperceptible pixel changes when layout/functionality tests pass. Stop when additional evidence is unlikely to change the decision.
- **Risk exception:** never abandon potentially serious security, privacy, accessibility, data-integrity, or production issues merely to save tokens. Report meaningful unresolved risk plainly.

Example: the 2026-10-21 CI header screenshot failures were traced to 3 color-channel-level pixels out of a 390×70 screenshot. That tiny rasterization difference should not consume an open-ended investigation or block an otherwise validated site change. This is a lesson about proportionality, not blanket permission to ignore CI.

## Standing authorization from site owner (2026-10-21)

Read the private ops repo's `DECISIONS.md` and `README.md` for the full approved three-tier authorization. Short version: **act independently within already approved scope; ask only for material changes in risk, cost, exposure or direction.** Routine investigations/tests/documentation/ops handoffs and ordinary commits are preapproved. Branches, fixes and PR creation within approved objectives are preapproved. Explicit owner approval is still required for merging to `main`, production deployments/configuration, security/privacy/secrets/exposure changes, sensitive or unapproved editorial publishing, protected `CONTEXT.md` or identity changes, and major strategy/cost decisions. Never bypass service-level permission requests. A passing PR is not permission to merge.

## Scale: personal hobby site (owner clarification, 2026-10-21)

This is a personal hobby project, **not a business-critical enterprise website**. Optimize for a working, welcoming site and enjoyable, low-friction development, not exhaustive perfection. Use lightweight checks and favor fixes visitors would notice. Do not spend excessive time/tokens on microscopic screenshots, rare cosmetic edge cases, or process ceremony. Still protect actual security/privacy, legal/image licensing, data integrity, meaningful accessibility and broken functionality. `Production` means the public hosting environment, not a commercial-grade SLA. Refer to the private ops README for the full agreed effort policy.

## Owner design principle (2026-10-21)

**If something doesn't help visitors understand, navigate, or investigate, it probably doesn't need to be there.** Prefer calm, clear design over decorative animation, repeated slogans, unnecessary whitespace and oversized visual effects. Remove low-value flourishes rather than replacing them with new flourishes; protect legibility, helpful imagery and navigation. The private ops README has this approved cross-assistant design direction. Keep changes and testing proportionate to a hobby website.

## Editorial scope — Christianity Apparently (owner decision, 2026-10-21)

**Mission:** Investigate Christianity's foundational truth claims through history, Scripture, textual criticism, archaeology, philosophy, science, and reason. Ask whether claims are historically and intellectually defensible, presenting the evidence, serious competing explanations, and uncertainties without forcing a verdict.

**In scope:** Jesus' life, identity, death and resurrection; biblical authorship, canon, transmission, interpretation and contradictions; historical development of core Christian beliefs; verifiable prophecy; biblical archaeology; God, suffering, miracles, salvation, doubt, and major philosophical objections. Relevant historical institutions/councils belong when needed to understand the evidence or doctrinal development.

**Out of scope for new editorial pitches:** Culture-war or current political controversy, partisan arguments, modern social-policy fights, denominational minutiae, lifestyle-rule FAQs and trivial practices (e.g. Halloween decorations, cremation rules). Do not turn the site into a general Christian advice or hot-take platform. Some existing pastoral/life content can remain; this decision guides *new investigations and proposed expansion*, not automatic deletions.

**Selection test:** Does this help someone investigate a consequential claim about Christianity's truth, historical reliability, or coherent interpretation? Is the issue substantial and supported by serious research? If not, don't pitch or build it. Avoid duplicate questions already answered. Political or ethical implications may arise incidentally in explaining history/texts; treat these factually without making them the page's agenda. Ask the owner before any deliberate expansion beyond this scope.
