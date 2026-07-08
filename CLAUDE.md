# ThreadKit

Reddit app on Devvit. Full product spec, architecture rationale, and data model: see `README.md` — read it before making architectural changes.

## One-line pitch

A generic, mod-configurable template engine for recurring Reddit threads: mods define structured form templates, users fill them out in-context, the app posts a clean formatted comment.

## Stack decisions (already made, don't relitigate without discussion)

- **Devvit Web** (React client + Node/Express server + `devvit.json`), not legacy Blocks-only — the mod template builder needs real UI.
- **Menu actions** (`location: comment/post`) are how users invoke a template — in Reddit's native three-dot menu on the thread itself, not a separate pinned app post.
- **Devvit Forms** for the structured input UI, built dynamically from a mod's template field list.
- **Redis** for storing templates, scoped per-subreddit install.
- Mod-only actions (e.g. template builder) use `forUserType: "moderator"`.

## Current status

Not yet scaffolded — this is a from-scratch project. Devvit MCP server (`devvit_search`, `devvit_logs`) is registered in Claude Code config. Next steps are in `README.md` under "Next steps" (scaffold from `devvit-template-react`, `devvit login`, `npm run dev`).

## Working notes

- Devvit CLI auth (`devvit login`) is an interactive browser OAuth flow — the user must run it themselves, not automatable.
- `npx devvit new` is an interactive wizard; prefer cloning `https://github.com/reddit/devvit-template-react` directly for scriptable scaffolding.
- Use the `devvit` MCP tools (`devvit_search`) to look up current Devvit API details instead of assuming from training data — this platform changes fast.
- Build the mod template builder before the user-facing fill-out flow; the fill-out flow depends on templates existing.
