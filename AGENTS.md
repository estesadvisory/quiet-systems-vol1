# Agent instructions (quiet-systems-vol1)

This repository is the **local source of truth** for Quiet Systems Vol. 1 work in the Grok CLI.
Web UI Grok Projects do **not** sync here. Continuity is: **disk + this file** (+ Memory MCP when used).

- **Local path:** `~/repos/quiet-systems-vol1`
- **GitHub:** https://github.com/estesadvisory/quiet-systems-vol1

## What this repo is

Public storefront + samples for **Quiet Systems Vol. 1** — 12 high-resolution abstract digital artworks by Michael Daniel Estes (MDE). Paid pack is a Stripe download; this repo is not the full-resolution product.

## Portfolio process (shared)

Cross-repo standards live in **[estesadvisory/portfolio-ops](https://github.com/estesadvisory/portfolio-ops)** (`docs/PHILOSOPHY.md`, `docs/OPS.md`, `docs/DELIVERY.md`, `docs/ISSUE_FIRST.md`).

1. **Delivery:** multi-step work → issue → **branch → PR → review → merge** (not direct `main`). See `docs/DELIVERY.md`.
2. **Issue-first:** announce `Tracking: owner/repo#N` (skill `issue-first`).
3. **Issue bodies** are source of truth; update bodies when closing.
4. **Priority in titles:** `[P0]`…`[P3]`; park as `[P3 / parked]` with unpark criteria.
5. **Small PRs**; `Refs #N` / `Fixes #N` on implementing commits.
6. **After PR:** `/review --pr N` → fix bugs on PR → agent merge (unless `hold` / `wait` / `don't merge`). File issues only for deferred findings.
7. **Never** embed PATs/tokens in `git remote` URLs — clean HTTPS + `gh auth` keyring (or SSH).
8. **No silent product breakage** across repos; file issues first for risky changes.
9. **Session harvest** after meaningful work: short MCP summary — portfolio-ops `docs/SESSION_HARVEST.md`.

## Repo-specific non-negotiables

- Attribution is required: “Artwork by MDE” or “Michael Daniel Estes (MDE)”. Do not strip the monogram or claim sole authorship of unmodified assets.
- Samples in git are previews only. Do not commit the paid full-resolution pack.
- Keep the Stripe purchase link accurate; do not invent prices or hosts.
- This is an **art product**, not Artifactum, ForgeLens, or consulting collateral. Do not paste other Estes product copy here.
- License SoT: [LICENSE.md](LICENSE.md) (pack ID MDE-QS-001).

## Useful links

- [README.md](README.md)
- Hub onboard: https://github.com/estesadvisory/portfolio-ops/issues/113
