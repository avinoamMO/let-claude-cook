# Squeeze the Lemon

**Find hidden product opportunities in the APIs you already pay for.**

You're paying for 10 APIs but only using 20% of their features. This Claude Code skill scans your codebase, reads the docs of every API you integrate with, and generates a ranked list of features you could build *today* — using capabilities you already have access to.

Think of it like opening your fridge and figuring out what meals you can cook right now.

## What it does

1. **Discovers every API** your product calls (SDKs, REST calls, webhooks, env vars — all of it)
2. **Reads their docs** and catalogs every endpoint you're *not* using
3. **Brainstorms concrete features** you could build with those unused capabilities
4. **Scores and ranks** each opportunity by your buyer personas
5. **Outputs a beautiful HTML report** that opens in your browser

The whole thing runs autonomously — you answer one question (buyer personas), then go to sleep. In the morning, you have a prioritized feature roadmap built from your existing API subscriptions.

## Install

Copy the skill file into your project:

```bash
# Option A: Clone and copy
git clone https://github.com/YOUR_USERNAME/squeeze-the-lemon.git
cp squeeze-the-lemon/.claude/skills/squeeze-the-lemon.md YOUR_PROJECT/.claude/skills/

# Option B: Just grab the file
curl -o .claude/skills/squeeze-the-lemon.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/squeeze-the-lemon/main/.claude/skills/squeeze-the-lemon.md
```

Make sure you have a `.claude/skills/` directory in your project root.

## Usage

In Claude Code, run:

```
/squeeze-the-lemon
```

It will ask you one question — whether you want to define your buyer personas or let it infer them from your codebase. After that, it runs hands-free.

**Tip:** Run it at the end of the day. It's thorough — depending on how many APIs you use, it can take 10-30 minutes. The output is an HTML file at `tasks/api-opportunities.html` that opens in your browser when done.

## Example output

The report includes:

| Section | What's in it |
|---------|-------------|
| **Executive Summary** | Total APIs, untapped capabilities, top 3 quick wins |
| **API Inventory** | Every API you use and what you currently do with it |
| **Untapped Capabilities** | What each API offers that you're not using |
| **Ranked Opportunities** | Scored feature ideas sorted by buyer persona value |
| **Quick Wins** | Low-effort, high-impact features you could ship this week |

Each opportunity includes the specific API endpoint(s) it would use, per-persona scores, and an effort estimate (S/M/L).

## Why this works

Most SaaS products integrate APIs for one specific job — screenshots, payments, analytics — and never look at what else is on the menu. But API providers ship new endpoints constantly, and your existing plan often includes capabilities competitors aren't using.

This skill automates the "what else can I cook with what's in the fridge?" question that product teams never have time to ask.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI, desktop, or IDE extension)
- Web search/fetch tools enabled (for pulling API documentation)
- A codebase with at least a few third-party API integrations

## License

MIT
