# Let Claude Cook

**Find hidden product opportunities in the APIs you already pay for.**

You're paying for 10 APIs but only using 20% of their features. This [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill scans your entire codebase, reads the docs of every API you integrate with, and generates a ranked list of features you could build *today* — using capabilities you already have access to.

Think of it like handing Claude the keys to your fridge and letting it cook up a feast from ingredients you forgot you had.

## What it does

1. **Inventories every API** your product calls, with the file and line of each call site
2. **Reads their current docs, pricing, and changelogs** and catalogs what you are *not* using
3. **Brainstorms concrete features and savings**, each tied to a specific endpoint and a specific place in your code
4. **Checks plan fit** for each paid vendor: over-provisioned, under-provisioned, or on the wrong billing shape for your usage
5. **Tries to kill every idea** with a skeptic pass: does the endpoint exist, is it on your plan, what does it cost, do the terms allow it
6. **Scores the survivors** by buyer persona and effort
7. **Writes an HTML report and a JSON file**, and can turn any opportunity into a build spec

It runs hands-free. Come back to a prioritized list of features built from the API subscriptions you already have.

## Install

Requires Claude Code 2.1.275 or later.

```
/plugin install let-claude-cook --marketplace avinoamMO/let-claude-cook
```

Or from a terminal:

```bash
claude plugin marketplace add avinoamMO/let-claude-cook
claude plugin install let-claude-cook@let-claude-cook
```

### Without the plugin system

Copy the skill into a single project. Run this from your project root:

```bash
mkdir -p .claude/skills/let-claude-cook && curl -fsSL \
  https://raw.githubusercontent.com/avinoamMO/let-claude-cook/main/skills/cook/SKILL.md \
  -o .claude/skills/let-claude-cook/SKILL.md
```

The command is then `/let-claude-cook` instead of `/let-claude-cook:cook`.

> **Upgrading from v1?** Delete the old `.claude/skills/let-claude-cook.md` file and install again with either method above.

## Usage

Open Claude Code in your project and run:

```
/let-claude-cook:cook
```

It infers your buyer personas from the product and states them at the top of the report. To supply your own:

```
/let-claude-cook:cook personas: agency owner who bills by retainer, in-house comms lead
```

The outputs land in `tasks/`:

- `api-opportunities.html` opens in your browser
- `api-opportunities.json` holds the same data for tooling and for the next run

**Turn an idea into a spec.** Pick any opportunity by its number or name:

```
/let-claude-cook:cook spec 3
```

This writes `tasks/spec-<name>.md` with the API call, a file manifest, failure handling, and testable acceptance criteria. It does not implement anything.

**Run it again later.** API providers ship constantly. A re-run reads the previous JSON and marks what is new.

Depending on how many APIs you use, a run takes roughly 10 to 30 minutes.

## What you get

| Section | What's in it |
|---------|-------------|
| **Summary** | Services found, opportunities that survived verification, top quick wins, personas used |
| **Quick wins** | Small effort, high value, and included in your plan |
| **Ranked opportunities** | Each with endpoint, doc link, where it attaches in your code, cost, per-persona scores with reasons |
| **Savings** | Services you pay for but barely call, overlapping vendors, calls that have a cheaper bulk or webhook variant |
| **Plan fit** | For each paid service: the plan you appear to be on, the plan your usage suggests, the estimated monthly difference, and what to confirm in the billing dashboard |
| **Service inventory** | Every API, what you use today with call sites, and what is untapped |
| **Considered and rejected** | Ideas that failed verification, and why |

Every opportunity carries a commercial status so "already paying for" is checked instead of assumed:

| Status | Meaning |
|--------|---------|
| **included** | On the plan you appear to be on, no extra charge |
| **metered** | Available, billed per call. The unit price is shown. |
| **upgrade** | Needs a higher tier or add-on |
| **unknown** | Docs or your plan could not be determined |

## How it works

```
Your Codebase
     |
     v
[1. Inventory]   ----> SDKs, env vars, HTTP calls, webhooks, configs,
     |                 with file:line for every call site
     v
[2. Research]    ----> one agent per service reads docs, pricing,
     |                 and changelog in parallel
     v
[3. Brainstorm]  ----> features and savings, each tied to an
     |                 endpoint and a place in your code
     v
[4. Skeptic]     ----> a fresh agent tries to refute each idea
     |
     v
[5. Score]       ----> value = strongest persona fit, vs effort
     |
     v
[6. Report]      ----> HTML + JSON, then optional build spec
```

Scores are not averaged across personas. A feature one buyer would pay for and another ignores is a strong feature, and an average would bury it.

## Why this works

Most products integrate APIs for one specific job — screenshots, payments, analytics — and never look at what else is on the menu. But API providers ship new endpoints constantly, and your existing plan often includes capabilities nobody in your market is using yet.

This skill automates the "what else can I cook with what's in the fridge?" question that product teams never have time to ask.

## Works with any stack

The skill is language and framework agnostic. It searches for API integrations using multiple strategies (package managers, imports, HTTP calls, env vars, config files) so it works whether your project is:

- Node.js / TypeScript
- Python / Django / FastAPI
- Ruby / Rails
- Go
- Java / Kotlin
- or anything else with third-party API calls

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — CLI, desktop app, or IDE extension
- A codebase with at least a few third-party API integrations
- Web search/fetch capability enabled in Claude Code (for pulling API docs)

## FAQ

**Q: Does it send my code anywhere?**
A: No. The skill runs locally in Claude Code. It reads your files and uses web search to fetch public API documentation. Search queries contain vendor and endpoint names only, and secret values are never read. Your code never leaves your machine (beyond what Claude Code normally does).

**Q: What if I have 50 APIs?**
A: It'll take longer but it handles it. The discovery loop is designed to be exhaustive. Budget 30-45 minutes for large codebases.

**Q: Can I customize the buyer personas?**
A: Yes. Pass them as an argument. Otherwise it infers them from your codebase (landing pages, pricing, docs) and shows them at the top of the report.

**Q: How does it know what plan I'm on?**
A: It looks for hints in your code and config, such as tier names and rate-limit constants. When it cannot tell, it says which tier a capability needs and marks the status as unknown.

**Q: What if an API's docs aren't publicly available?**
A: It'll note what it couldn't access and work with what it found. You can always re-run after adding notes about private APIs.

## License

MIT

---

Built by [@avinoamMO](https://github.com/avinoamMO). Made with [Claude Code](https://docs.anthropic.com/en/docs/claude-code).
