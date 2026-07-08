# ThreadKit

A Reddit app (built on [Devvit](https://developers.reddit.com)) that turns messy recurring threads into guided, high-quality community workflows.

## Problem

Recurring threads (daily discussions, weekly Q&As, "what should I buy?", troubleshooting, race reports, etc.) are valuable but get messy: users ask the same questions without enough context, and mods/community members end up asking the same follow-up questions over and over.

## Concept

ThreadKit is a **generic, mod-configurable template engine** for recurring threads — not a single-purpose bot.

- Mods define a **template**: a set of structured fields relevant to a recurring thread type.
- Users trigger the template **from inside the thread itself** (via a native Reddit menu action, not just a separate pinned app post) and fill out a short form.
- ThreadKit formats the answers into a clean, consistent comment posted to the thread.

## Worked example: r/running

Instead of a user posting "What shoes should I buy?", ThreadKit prompts for: current shoes, weekly mileage, surface, injury history, foot width, budget, race/training goal, likes/dislikes of past shoes — then posts a clean formatted comment with all of that context.

Other running templates: injury triage, training plan help, race pacing, "why am I getting slower," weekly mileage critique, post-Couch-to-5K next steps, race report builder.

The same engine should generalize to other subreddits (r/buildapc build-help, r/personalfinance budget/debt, r/cooking recipe troubleshooting, r/homeimprovement project help, r/fitness form checks, etc.) via mod-authored templates — running is the first vertical, not the ceiling.

## MVP scope: "Recurring Thread Form Builder"

1. Mods create a template (name + ordered list of fields) for a recurring thread type.
2. Users invoke the template from inside a thread.
3. App shows a structured form (Devvit Forms).
4. On submit, app generates a formatted comment containing the answers.
5. Mods can pin/feature the best templates.

**Explicitly out of scope for MVP:** cross-subreddit template sharing, FAQ nudges, saved user profiles, weekly auto-summaries, mod analytics. These are plausible v2 features, not MVP.

## Architecture decisions

- **Devvit Web** (React client + Node/Express server + `devvit.json`), not legacy Blocks-only. Reasoning: the mod-facing template builder needs real UI (add/remove/reorder fields, edit output format), which is a much better fit for React than Devvit's Blocks UI. Devvit Web is also Reddit's forward direction for AI-assisted app development.
- **In-context invocation via [Menu Actions](https://developers.reddit.com/docs/capabilities/client/menu-actions.md):** a `location: "comment"` or `"post"` menu item ("Fill out template") puts ThreadKit directly in Reddit's native three-dot menu on the actual thread, rather than requiring users to find a separate pinned app post. This was the open question from initial scoping — resolved: yes, Devvit supports this directly.
- **[Forms](https://developers.reddit.com/docs/capabilities/client/forms.md)** for the structured input UI (dynamically built from a mod's template field list).
- **[Redis](https://developers.reddit.com/docs/capabilities/server/redis.md)** for storing templates, scoped per-subreddit install.
- **Reddit API (`@devvit/web/server`)** for posting the generated comment (`reddit.submitComment` or similar) and for `submitCustomPost` if a dedicated custom post type is used for the recurring-thread wrapper.
- Moderator-only actions use `forUserType: "moderator"` on the menu item (e.g. "Manage ThreadKit templates" at `location: "subreddit"`).

### Rough data model

```
Template {
  id
  subredditId
  name                // e.g. "Shoe Advice"
  fields: Field[]      // ordered
  outputFormat         // template string for the generated comment
}

Field {
  name
  label
  type                 // string, paragraph, select, number, boolean...
  required
}
```

## Setup status

- [x] Devvit MCP server added to Claude Code (`claude mcp add devvit -- npx -y @devvit/mcp`) — gives `devvit_search` (doc search) and `devvit_logs` tools once the session/editor picks up the MCP config.
- [x] Project scaffold (`npm create devvit@latest --template=react`, flattened to repo root). App/Reddit slug is `thread-kit` (`threadkit` was already taken) — this is the name registered with Reddit's platform, referenced in `devvit.json` and `package.json`; don't rename it without re-registering.
- [ ] Devvit CLI auth (`npx devvit login` — interactive browser OAuth, must be run by hand)
- [ ] First playtest (`npm run dev`)
- [ ] GitHub repo (local git initialized; `gh` CLI needs re-auth — `gh auth login -h github.com` — before a remote repo can be created/pushed)

## Next steps

1. `npx devvit login` (interactive — do this yourself in a real terminal).
2. `npm run dev` — spins up a playtest subreddit automatically.
3. Re-auth `gh` and push to a new public GitHub repo.
4. Build the mod template builder (subreddit-scoped menu action + form/UI) before the user-facing fill-out flow, since the fill-out flow depends on templates existing.

## Reference docs

- Devvit Web overview: https://developers.reddit.com/docs/capabilities/devvit-web/devvit_web_overview.md
- devvit.json config: https://developers.reddit.com/docs/capabilities/devvit-web/devvit_web_configuration.md
- Menu actions: https://developers.reddit.com/docs/capabilities/client/menu-actions.md
- Forms: https://developers.reddit.com/docs/capabilities/client/forms.md
- Redis: https://developers.reddit.com/docs/capabilities/server/redis.md
- Triggers: https://developers.reddit.com/docs/capabilities/server/triggers.md
- Devvit CLI: https://developers.reddit.com/docs/guides/tools/devvit_cli.md
- Template library: https://developers.reddit.com/docs/examples/template-library.md
- AI tooling (MCP, llms.txt): https://developers.reddit.com/docs/guides/ai/ai.md
