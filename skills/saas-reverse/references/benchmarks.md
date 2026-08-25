# SaaS Benchmarks for Estimation

Reference rates for reverse revenue math (Mode B) and economics estimates (Mode A §6). These are directional industry medians, not laws — always present ranges, name the benchmark you used, and prefer any real number the user or the evidence provides over these defaults. When a modeled result looks surprising, the first suspect is a benchmark that doesn't fit the segment.

## Revenue per employee (for ARR-from-headcount estimates)
| Stage | ARR per employee |
|-------|------------------|
| Seed / pre-PMF | $0–100k |
| Series A–B, scaling | $100–200k |
| Efficient growth stage | $200–300k |
| Public / best-in-class | $300–500k+ |

Cross-check: total funding raised ≈ 1–2× current ARR for venture-backed companies at Series B+ (capital-efficient companies sit below 1×).

## ACV bands and what they force
| ACV | Viable motion | Sales cycle |
|-----|---------------|-------------|
| < $1k | Pure self-serve; no humans in the loop | Minutes–days |
| $1k–10k | PLG + light inside sales assist | Days–weeks |
| $10k–50k | Inside sales / hybrid | 1–3 months |
| $50k–150k | Field sales, multi-stakeholder | 3–6 months |
| > $150k | Enterprise motion, procurement, security review | 6–12+ months |

If a teardown shows pricing in one band but GTM signals from another, that mismatch is a finding — it usually means a transition in progress or a margin problem.

## Funnel conversion rates (annual-recurring B2B)
| Stage | Conservative | Typical | Good |
|-------|-------------|---------|------|
| Website visitor → lead | 0.5% | 1–2% | 3%+ |
| Lead → MQL | 20% | 30% | 40% |
| MQL → SQL/opportunity | 10% | 20% | 30% |
| Opportunity → closed-won (sales-led) | 15% | 20–25% | 30%+ |
| Free trial → paid (PLG, no touch) | 2% | 4–6% | 10%+ |
| Free trial → paid (assisted) | 10% | 15% | 25% |
| Freemium → paid | 1% | 2–4% | 5%+ |

## Retention & churn (annual)
| Segment | Gross logo churn | Net revenue retention |
|---------|------------------|-----------------------|
| SMB | 15–30% | 90–100% |
| Mid-market | 10–15% | 100–110% |
| Enterprise | 5–8% | 110–130% |

Reverse-math note: gross adds needed = target customers ÷ (1 − churn). At SMB churn a growth target quietly doubles the sales job; say so explicitly.

## Efficiency yardsticks (for the "is this plan sane?" check)
- **CAC payback**: good < 12 months, acceptable < 18, alarming > 24
- **LTV:CAC**: healthy ≥ 3:1 (below 1.5 the model doesn't work; above 5 they're likely under-investing in growth)
- **Rule of 40**: growth % + profit margin % ≥ 40 for a healthy scale-up
- **Magic number** (net new ARR ÷ prior-quarter S&M spend): > 0.75 means step on the gas; < 0.5 means the motion isn't working
- **Burn multiple** (net burn ÷ net new ARR): < 1 excellent, 1–2 fine, > 3 alarming

## Review-count ARR cross-check
G2/Capterra reviews are left by very roughly 1–5% of a product's customer base (higher for SMB tools that campaign for reviews, lower for enterprise). Customer count ≈ review count ÷ 0.01–0.05, then × implied ACV. Wide error bars — use only to corroborate another method, never alone.
