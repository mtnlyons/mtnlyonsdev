# mtnlyonsdev

Main brand landing page for [mtnlyons.dev](https://mtnlyons.dev) — served via Cloudflare Pages, repo-connected.

Brand tokens (locked 2026-12-24/26, canonical ledger in the private vault at `Machine/brand/DESIGN.md`):

| token | hex | role |
|---|---|---|
| bg | `#282828` | page background |
| surface | `#3c3836` | raised surfaces |
| fg | `#ebdbb2` | primary text |
| accent.bright | `#8ec07c` | emphasis (AA 7.01 on bg) |
| accent.neutral | `#689d6a` | secondary (AA 4.65 on bg; large-text-only on surface) |
| accent.faded | `#427b58` | muted/decorative only — never informational text |

Type direction: Space Grotesk lowercase (primary), monospace + cursor block (backup). Voice: precise · nonsensical · hopeful.

Current state: fork A (terminal-ridge) adopted as the main landing lineage per owner selection 2026-12-27 (commit `33e683a`); Space Grotesk 500/700 vendored under `assets/fonts/` (SIL OFL 1.1, license in `OFL.txt`) so fork A's relative font URLs resolve in production. Mascot placement (M1/M2/M3 options awaiting owner pick) and the final generated-token build are pending — @polly pipeline replaces index.html again by design.
