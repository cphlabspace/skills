---
name: saas-reverse
description: Reverse-engineer a SaaS product or business model into a structured, evidence-based teardown — pricing and packaging, ideal customer profile, go-to-market motion, tech and team signals, and estimated unit economics — or work backwards from a revenue target to the funnel needed to hit it. Use whenever the user asks to tear down, reverse-engineer, analyze, or benchmark a SaaS product or competitor ("how does X make money", "what would it take to build X", "analyze X's pricing", "is X PLG or sales-led"), asks for a build-vs-buy assessment of a SaaS tool, or wants reverse revenue math ("what does it take to reach €1M ARR"). Trigger even on casual phrasings like "check out competitor X" or "should we build this ourselves" when the target is a software product or subscription business.
---

# SaaS Reverse

Turn a SaaS product name or URL — or a revenue target — into a decision-ready analysis. The skill has three modes; pick the one the request implies, or combine them.

| Mode | User asks something like | Deliverable |
|------|--------------------------|-------------|
| **A. Product teardown** | "Tear down / analyze / reverse-engineer X", "how does X make money", "competitor analysis of X" | Full teardown report (see template) |
| **B. Reverse revenue math** | "What does it take to reach $X ARR", "how many customers/leads do we need" | Backwards funnel model with scenarios |
| **C. Build-vs-buy** | "Could we build X ourselves", "what would it take to replicate X" | Feature/effort decomposition + recommendation |

If the request is ambiguous, default to Mode A and include a short Mode B section — the teardown is the foundation the other two build on anyway.

## Ground rules (all modes)

- **Evidence first, inference second.** Every claim gets one of three labels: **[fact]** (directly observed on a primary source), **[inference]** (reasoned from observed signals — say which), or **[estimate]** (modeled number — show the arithmetic). A teardown full of unlabeled guesses is worse than useless because it reads as confident.
- **Public sources only.** Pricing pages, docs, changelogs, status pages, review sites, job boards, funding databases, public filings, archived pages. Never suggest scraping behind logins, probing infrastructure, or anything that violates a site's terms. This is competitive intelligence, not intrusion.
- **Date everything.** SaaS pricing and packaging change constantly. Stamp the report with the research date and note when a source looks stale.
- **State the currency** and convert consistently when the user's context is non-USD (e.g. EUR for European users).

## Mode A — Product teardown

### 1. Gather evidence

Work through these sources with WebSearch/WebFetch (skip what's unavailable, note what you skipped). Run independent fetches in parallel.

1. **Pricing page** — tiers, price points, the value metric (per seat? per usage unit? flat?), what features fence the tiers, free tier/trial, annual-vs-monthly discount, "Contact sales" thresholds.
2. **Homepage + product pages** — positioning claim, who they name as the buyer, integrations touted, competitors they compare against.
3. **Docs & changelog** — real feature depth, release cadence (a proxy for engineering investment), API surface.
4. **Review sites** (G2, Capterra, TrustRadius) — reviewer job titles and company sizes reveal the *actual* ICP, which often differs from the marketed one; complaints reveal the moat's weak points.
5. **Jobs page / LinkedIn postings** — headcount by function is the single best public signal of GTM motion and roadmap (many AEs/SDRs → sales-led; heavy growth-engineering → PLG; a "Solutions Architect, Enterprise" posting → moving upmarket).
6. **Funding & company data** (Crunchbase, press releases, filings) — capital raised, last round, stated ARR if any, employee count over time.
7. **Tech signals** — BuiltWith-style lookups, public GitHub orgs, status page (infra provider), job-post tech stacks.
8. **Wayback Machine** on the pricing page — pricing history shows where they found (or lost) pricing power.

### 2. Analyze

Read `references/teardown-template.md` for the full report structure and fill every section. The analytical core:

- **Packaging logic**: identify the value metric and the fences, then ask *why* — what expansion behavior is the pricing designed to capture? Good-better-best with a usage meter means land-and-expand; pure per-seat means they monetize headcount growth.
- **GTM motion**: classify as PLG, sales-led, or hybrid from signals (self-serve signup? credit card on free trial? "book a demo" only? SDR job posts?). The motion determines their CAC structure and where they're beatable.
- **Moat assessment**: data gravity, integrations, workflow lock-in, network effects, brand — rate each honestly; most SaaS moats are integration + switching-cost, not technology.
- **Estimated economics**: model ARR from employee count, funding, review volume, or pricing × plausible customer counts. Use ranges, show the arithmetic, cross-check at least two independent methods, and reconcile if they disagree. Benchmarks for the model live in `references/benchmarks.md`.

## Mode B — Reverse revenue math

Work strictly backwards from the target, one funnel stage at a time, using the conversion benchmarks in `references/benchmarks.md` (read it before modeling — don't invent rates):

```
Target ARR
→ ÷ ACV                    = customers needed
→ ÷ (1 − annual churn)     = gross adds needed (churn refills the bucket)
→ ÷ win rate               = qualified opportunities needed
→ ÷ MQL→SQL rate           = leads needed
→ ÷ visitor→lead rate      = traffic needed
→ ÷ 12                     = monthly figures a team can sanity-check
```

Present **three scenarios** (conservative / base / optimistic) as a table, state every assumed rate with its benchmark source, and end with the "so what": which single assumption the outcome is most sensitive to, and what the monthly operating cadence (deals/month, leads/month) actually looks like — that's the number that makes a target feel real or absurd. If the user gave an ACV or motion, anchor on it; otherwise derive it from Mode A findings or ask nothing and present per-ACV variants.

## Mode C — Build-vs-buy

1. Decompose the target product into capability blocks (from docs/feature pages, not the marketing site).
2. For each block: estimate build effort (person-months, in ranges), flag the deceptively hard ones (auth/SSO, billing, integrations, compliance, the last 20% of polish), and note off-the-shelf components that shortcut it.
3. Total the build cost (loaded engineering cost × time) **plus ongoing maintenance at 15–20%/year** — omitting maintenance is the classic error that makes "build" look cheap.
4. Compare against N years of subscription cost at realistic seat/usage growth, include opportunity cost of the engineering time, and give a clear recommendation with the crossover point ("buy below ~X seats / build only if Y is strategic").

## Output

- Deliver the report in the conversation in the template structure. Lead with a 5-bullet executive summary — the reader should get the verdict without scrolling.
- Keep tables for enumerable facts (tiers, scenarios, capability blocks); put reasoning in prose.
- Close every report with **Confidence & gaps**: what's solid, what's guessed, and which single piece of missing information would most change the conclusion.
- If the environment supports publishing an HTML artifact and the report is a shareable deliverable (competitor teardown for a team, build-vs-buy case for a decision), offer or produce one.
