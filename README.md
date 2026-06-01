# max-ai-analyze-fix — Blind Customer-Journey QA (Claude Code skill)

Test any web app the way a **real user** does. An AI tester with **no knowledge of your
routes or selectors** discovers and exercises features by clicking only what's visible on
screen, then reports what's broken — or what a real user simply can't find.

The journey suite isn't hardcoded: a second agent **studies your app and generates it**, so
the tooling works for any product in any UI language.

> 🇷🇺 [Русская версия — README.ru.md](./README.ru.md)

## Why blind?

Most E2E tests are written by people who know the routes and click by `data-testid`. They
prove the code does what the author expected — but they can't tell you a feature is
**undiscoverable**, that an error message is in the wrong language, or that the happy path is
confusing. A blind tester can: if it can't find a feature by looking at the UI, neither can
your users.

## What's inside

| Component | Role |
|-----------|------|
| **`journey-architect`** agent | Studies the live app (and optionally its repo) → generates a tailored `journeys.json` + fixtures + config |
| **`journey-tester`** agent | Runs ONE journey blind via Playwright MCP, reports PASS / FAIL / BLOCKED with repro + screenshot + suggested fix |
| **`SKILL.md`** | Orchestrates the full loop: generate → run → aggregate → (optional) fix |
| **`runner/`** | MCP-free headless Playwright runner for fast batch capture / CI |
| **`schema/` · `examples/` · `templates/` · `config/`** | Journey schema, a generic example suite, report templates, config skeleton |

## Install

### Option A — as a Claude Code skill
```bash
npx skills add MeShele/max-ai-analyze-fix-skill
```
This installs the `journey-qa` skill. To also get the agents, copy them into your project
(skills don't install agents automatically):
```bash
# from a clone of this repo:
mkdir -p .claude/agents && cp agents/*.md .claude/agents/
```

### Option B — clone & copy
```bash
git clone https://github.com/MeShele/max-ai-analyze-fix-skill
cp max-ai-analyze-fix-skill/agents/*.md   .claude/agents/
mkdir -p .claude/skills/journey-qa
cp max-ai-analyze-fix-skill/SKILL.md      .claude/skills/journey-qa/
# bring the runner + helpers along if you want the headless mode:
cp -r max-ai-analyze-fix-skill/{runner,schema,templates,config,examples} .claude/skills/journey-qa/
```

### Prerequisite — Playwright MCP
```bash
claude mcp add playwright npx '@playwright/mcp@latest'
```
(Restart Claude Code so the `mcp__playwright__*` tools appear.) The headless `runner/` works
without MCP but needs Node + `npm install` in `runner/`.

## Quickstart

```bash
# 1. configure
cp config/journey-qa.config.example.json journey-qa.config.json   # set base_url, lang, labels
cp env.example .env                                               # set TEST_PASSWORD
#    map fixtures → throwaway STAGING accounts (see templates/fixtures.template.md)

# 2. in Claude Code, generate a suite for your app
#    → spawns journey-architect against $JOURNEY_BASE, writes journeys.json
"Generate a journey suite for https://staging.my-app.com"

# 3. run it blind (sequentially)
"Run the journeys with journey-tester and summarize the bugs"

# 4. read BUGS.md + SUMMARY.md, fix, re-run only the failed ones
```

Or, MCP-free batch capture:
```bash
cd runner && npm install
JOURNEY_BASE=https://staging.my-app.com TEST_PASSWORD=… node capture.mjs
node show.mjs --category B_user
```

## How a journey looks

```json
{
  "id": "J004",
  "category": "B_user",
  "title": "User can log in and reach their dashboard",
  "actor": "verified_user",
  "starting_url": "/",
  "intent": "I log in and expect to land on my dashboard.",
  "expected_observations": [
    "Login succeeds (URL is no longer the login screen)",
    "The header shows a logged-in state",
    "A personalised dashboard with my content is visible"
  ],
  "negative": false
}
```
`actor` is an **archetype** (mapped to a test account in config), not a raw email.
`expected_observations` are checked by **what a user sees**, never by selectors. Full schema:
[`schema/journey.schema.json`](./schema/journey.schema.json). A complete generic example:
[`examples/journeys.example.json`](./examples/journeys.example.json).

## Safety

- Point everything at **staging** with **throwaway** QA accounts. Never wire real-user
  credentials into the config.
- Exploration and the headless runner are **read-only**. Full journeys that create data
  should use disposable fixtures (e.g. an `@example.test` domain) and be cleaned up — keep
  test data out of any production/business reports.
- The tester **never edits code**; it only suggests a fix direction. Fixing is a separate,
  explicit step you drive.

## License

MIT — see [LICENSE](./LICENSE). Share freely.
