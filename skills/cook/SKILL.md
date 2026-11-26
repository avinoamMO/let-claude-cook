---
name: cook
description: Audit the third-party APIs a codebase integrates with and find product features that could be built from capabilities the team already pays for but does not use. Produces a verified, ranked HTML report plus a JSON file. Use when the user asks to "let Claude cook", find untapped API capabilities, mine existing integrations for feature ideas, audit API spend or overlap, or turn a previously found opportunity into a build spec.
argument-hint: "[personas: ...] | spec <number or name>"
---

# Let Claude Cook

Most products integrate an API for one job and never look at the rest of the menu. Your task is to open the fridge: find every external service this codebase talks to, learn what each one offers beyond what is used today, and work out what could be cooked from ingredients the team already has.

The report is only useful if a product lead can act on it without re-checking your work. A long list of plausible ideas is worth little. A short list where every idea is grounded in the code, confirmed against the provider's current docs, and honest about what it costs is worth a lot. Optimize for that.

## Invocation

Read the arguments the user passed, if any.

- **No arguments**: run the full discovery below.
- **Persona text** (for example `personas: agency owner, in-house PR lead`): run the full discovery and score against those personas.
- **`spec <number or name>`**: skip discovery and go to "Spec mode" at the end.

Run the whole thing without stopping to ask questions. If personas were not supplied, infer two to four from the product itself: landing and pricing pages, onboarding flows, plan names, marketing copy, the README. State the inferred personas at the top of the report so the user can correct them and re-run.

If `tasks/api-opportunities.json` exists from an earlier run, read it before you start. You will use it to mark what is new.

## 1. Inventory the integrations

Build a complete list of external services the product calls. Come at it from several directions, because each one misses things the others catch:

- dependency manifests and lockfiles, for SDKs
- env var names and config templates, for keys, base URLs, and hosts
- HTTP client calls and hard-coded domains
- inbound webhook handlers and OAuth flows
- infrastructure files, CI config, and docs that mention a vendor

For each service record: what the product uses it for, exactly which endpoints, SDK methods, or features are called, and a `file:line` for each call site. The call sites are the evidence for everything that follows, so collect them carefully. Also note any hint about the plan the team is on: tier names in config, rate-limit constants, feature flags, comments, billing code. And note anything that indicates how heavily each service is used: call frequency implied by cron schedules and request paths, batch sizes, quota or usage counters, caching in front of the call, seat counts.

Before moving on, ask what a pass like this typically misses: services called only from scripts or cron jobs, vendors reached through a proxy or internal wrapper, analytics and monitoring loaded from the frontend, a second repo or service directory. Check those.

Never read or print secret values. Env var names are enough.

## 2. Research what each service offers

For each service, read its current documentation, API reference, pricing page, and changelog, and catalog what the product is not using. If you can run subagents, give each service to its own research agent in parallel and have it return a structured list. That is faster and keeps this context clear for synthesis. Give each agent the list of what is already used so it reports only the gap.

Search queries and fetched URLs should contain vendor and endpoint names only, never the user's code or business details.

Worth looking for:

- endpoints and features reachable with the existing credentials that are never called
- batch or bulk variants of calls made one at a time
- webhooks or streaming for data that is currently polled
- response fields already returned by calls the product makes but then discarded
- recent additions and betas from the changelog
- capabilities that become interesting when combined with another service in the stack

For every capability, capture the doc URL and its commercial status:

- **included**: available on the plan the team appears to be on at no extra charge
- **metered**: available, but billed per call or per unit. Record the unit price.
- **upgrade**: requires a higher tier or an add-on. Record which.
- **unknown**: the docs do not say, or the team's plan cannot be determined

While on the pricing page, record the provider's plan ladder: each tier's price, its included quota, its overage rate, and the features that are gated to it. Step 3 needs this to judge whether the team is on the right plan.

"Already paying for" is the whole promise of this report, so do not assume it. When the plan cannot be determined from the code, say which tier the capability needs and leave the status as unknown rather than guessing.

If web access is unavailable, say so prominently in the report and mark every capability as unverified, drawn from model knowledge with a possibly outdated view of the API.

## 3. Find the opportunities

Turn unused capabilities into concrete features for this product. Read enough of the product, its main screens, data model, and core workflow, to place each idea somewhere specific. "Use more of the data" is not an idea. "Show a 12-month traffic trend sparkline on each coverage card, from the historical endpoint of the SEO provider already called in `enrich.ts`" is.

Useful angles: enriching an existing view, a new workflow or section, better freshness or accuracy, something no competitor in this market does, and combinations of two services that neither could power alone.

Look for savings as well as features, since they are often the fastest win:

- services that are paid for but barely called, or called only from dead code
- two services doing the same job
- one-at-a-time or polling patterns where a bulk or webhook variant would cut the bill
- a paid service whose job another service already in the stack includes for free

Then check plan fit for each paid service, comparing how the product uses it against the plan ladder you recorded:

- **over-provisioned**: the usage and the features actually called would fit a cheaper tier
- **under-provisioned**: usage likely exceeds the included quota, so the team pays overage that a higher tier or a committed-use plan would undercut
- **wrong shape**: pay-as-you-go where a subscription is cheaper at this volume, or the reverse, or monthly billing where an annual discount applies
- **paying for a gated feature that is never called**: the only reason to be on this tier is a feature the code does not use

State the recommended plan, the estimated monthly difference, and the evidence. Usage volume can rarely be read precisely from code, so give the volume assumption you used and the break-even point, and tell the reader which number to check in the provider's billing dashboard to confirm. If neither the current plan nor the volume can be estimated, say what to look up rather than recommending a change.

Each opportunity names the exact endpoint or feature it relies on, the doc URL, and where in the codebase it would attach.

## 4. Try to kill each idea

Before ranking, challenge every opportunity as a skeptical staff engineer would. With subagents available, hand batches to a fresh agent whose only job is to refute them, without sharing your reasoning for why they are good. Check:

- Does the endpoint exist today and return what the idea needs? Re-read the reference rather than trusting the summary.
- Do rate limits, quotas, latency, or data freshness make it impractical at this product's volume?
- Do the provider's terms allow this use, especially displaying, storing, or reselling the data?
- Does the product already do this somewhere you missed?
- Is the commercial status right, and what would it cost per month at realistic volume?

Put plan-fit recommendations through the same challenge: is the pricing current, does the cheaper tier drop a feature or limit the product depends on, and does the saving survive a different but plausible volume?

Drop what fails, correct what was partly wrong, and keep the casualties. A short "considered and rejected" list with the reason for each shows the reader the survivors were tested and saves them from re-proposing dead ideas.

## 5. Score and rank

Score each surviving opportunity 1 to 10 for each persona, with a one-line reason per score. Ask whether this would change the persona's decision to buy or stay, not whether they would find it mildly nice.

Do not average the personas. A feature one buyer would pay for and another ignores is a strong feature, and averaging buries it. The headline **value** is the highest persona score. Use the mean only to break ties.

Estimate effort from the actual code the change would touch:

- **S**: hours. Mostly wiring an endpoint into an existing surface.
- **M**: a day or two. Some UI and data work.
- **L**: a week or more. New infrastructure, design work, or complex logic.

Rank by value, then by lower effort, then by better commercial status. A **quick win** is S effort, value 7 or higher, and status included.

## 6. Write the outputs

Write two files. Create `tasks/` if needed.

**`tasks/api-opportunities.json`** is the machine-readable record: run date, personas, the service inventory with call sites, each opportunity with a stable id (a slug of its name), endpoints, doc URLs, commercial status, monthly cost estimate, persona scores with reasons, value, effort, and attachment point, plus the savings, the plan-fit findings, and the rejected ideas. If a previous file existed, set `"new": true` on opportunities whose id was not in it, and carry forward a `"firstSeen"` date for the rest.

**`tasks/api-opportunities.html`** is the report a person reads. Make it a single self-contained file with no external requests, readable in light and dark mode and on a phone. Lead with what the reader should do, then let them drill down:

1. **Summary**: services found, opportunities that survived verification, how many were rejected, and the top three quick wins. Show the personas used and whether they were supplied or inferred. On a re-run, say what is new since last time.
2. **Quick wins**: the cards a team could ship this week.
3. **Ranked opportunities**: each with name, a two-sentence description, the endpoint and a link to its docs, where it attaches in the code, commercial status with cost, per-persona scores with reasons, value, and effort. Mark new ones on a re-run.
4. **Savings**: unused, redundant, or inefficiently called services, with the estimated saving, followed by a plan-fit table: service, apparent current plan, recommended plan, estimated monthly difference, the volume assumption behind it, and what to check in the billing dashboard.
5. **Service inventory**: each service, what it is used for today with call sites, and its untapped capabilities.
6. **Considered and rejected**: each dropped idea and why.
7. **How to read this**: a short note on what was verified against live docs, what could not be verified, and the plan assumptions made.

Color and badges should carry meaning the reader needs, such as commercial status, effort, and value, and nothing else.

Open the report when done (`open` on macOS, `xdg-open` on Linux, `start` on Windows). Then tell the user in a few sentences what the best three opportunities are, anything that could not be verified, and that `spec <number>` will turn any of them into a build spec.

## Spec mode

When invoked with `spec <number or name>`, read `tasks/api-opportunities.json` and find the opportunity. If the file is missing, say that a discovery run is needed first.

Re-read the relevant doc pages and the code at the attachment point, since both may have changed. Then write `tasks/spec-<id>.md` that an engineer or coding agent could implement without making product decisions:

- the user-facing behavior, in a short paragraph
- the API call: endpoint, parameters, auth, response fields used, rate limits, cost
- a file manifest: files to create and modify, each with what changes and an anchor in the existing code
- data model and caching changes, if any
- failure handling for the provider being slow, erroring, or returning nothing
- acceptance criteria that can each be checked by a command or a specific observable behavior
- open questions that only the team can answer

Do not implement it. Report the path and the open questions.
