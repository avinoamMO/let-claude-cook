# Squeeze the Lemon

Find hidden product opportunities in the APIs you already pay for.

---

You are running an autonomous "Squeeze the Lemon" discovery workflow.

The goal: find every API this product integrates with, read their docs, and brainstorm new features the team could build using capabilities they are ALREADY paying for but not leveraging. Think of it like opening the fridge and figuring out what meals you can cook with what's already there.

## Before you start — one question

Ask the user:

> Do you want to provide your buyer personas, or should I infer them from the codebase and product?

Wait for their answer.

- If they provide personas, use those for scoring.
- If they say infer, study the codebase (landing pages, pricing page, onboarding flows, docs, marketing copy, README) to identify 2-4 buyer personas with their key priorities. Show the user what you came up with and proceed immediately without waiting for approval.

This is the ONLY question you will ask. Everything after this runs end-to-end autonomously until the final output.

## Step 1: API Discovery (loop until exhaustive)

Scan the entire codebase — source files, env vars, config files, package.json / requirements.txt / Gemfile / go.mod, route handlers, services, utils, SDK imports, fetch/axios/http calls, webhook handlers, middleware — and compile a complete list of every external API and data service this product calls.

For each, note:
- Service name and base URL
- What the product currently uses it for
- Which specific endpoints/features are actually called

Keep looping through different search strategies until you are confident the list is exhaustive:
1. Search for imports of known SDK packages
2. Grep for API base URLs and domains in env vars and config
3. Search for HTTP client calls (fetch, axios, got, requests, http.get, etc.)
4. Look for webhook handlers (incoming API callbacks)
5. Check for API keys and secrets references in env/config templates
6. Read documentation and README files for mentioned integrations
7. Search for OAuth flows and auth middleware

After each pass, ask yourself: "What could I have missed?" and run one more targeted search. Don't stop at the first pass.

## Step 2: Fetch API Capabilities

For each discovered API, fetch or research their full documentation. Use web search and web fetch tools to pull current docs pages. For each service, catalog ALL available endpoints and features — especially the ones the product is NOT currently using.

Focus on:
- Endpoints the product has credentials for but never calls
- Higher-tier data available on the same plan
- Batch/bulk variants of endpoints currently called one-at-a-time
- Webhook/streaming options for data currently polled
- Beta or recently-added features
- Capabilities that overlap interestingly with OTHER APIs in the stack

## Step 3: Opportunity Brainstorm

For each unused API capability, brainstorm concrete product features or enhancements. Think about:

- **Enrich** — add new data to existing views, pages, reports, or dashboards
- **Create** — build entirely new sections, visualizations, or workflows
- **Improve** — better data quality, freshness, accuracy, or coverage
- **Differentiate** — "no competitor does this" features
- **Cross-pollinate** — combine data from 2+ APIs into a single feature that neither could power alone

Be specific and concrete. Not "use more data" but "add a Domain Traffic Trend sparkline to the coverage card using DataForSEO's historical rank tracking endpoint."

Every idea must reference the specific API endpoint(s) it would use.

## Step 4: Score & Rank

Score each opportunity 1-10 across each buyer persona (provided or inferred in the setup step). Consider:
- How much does this persona care about this data/feature?
- Would this influence their purchase or retention decision?
- Does this solve a pain point or create a "wow" moment?

Also estimate implementation effort:
- **S** — a few hours, mostly wiring up an existing endpoint
- **M** — a day or two, needs some UI/UX work
- **L** — a week+, needs design, new infrastructure, or complex logic

Final score = average across personas. Sort descending.

## Step 5: Output

Generate a single self-contained HTML file at `tasks/api-opportunities.html` with clean, modern styling. Use:
- System font stack (no external dependencies)
- Cards or table layout
- Color-coded scores (green 8-10, yellow 5-7, red 1-4)
- Sticky header with summary stats
- Collapsible sections

Include these sections:

### 1. Executive Summary
- Total APIs found, total untapped capabilities, total opportunities identified
- Top 3 quick wins highlighted

### 2. API Inventory
Table of all discovered APIs: name, current usage summary, # of untapped endpoints

### 3. Untapped Capabilities
For each API: what it offers that the product doesn't use yet, grouped by API

### 4. Ranked Opportunities
Numbered list sorted by score, each showing:
- Feature name (bold)
- 1-2 sentence description
- Which API(s) and endpoint(s) it leverages
- Per-persona scores + final score (color-coded)
- Effort estimate badge (S/M/L)

### 5. Quick Wins
Top 5 opportunities that are Small effort + score >= 7, highlighted with a distinct style

When the file is written, open it in the default browser automatically using `open` (macOS) or `xdg-open` (Linux).
