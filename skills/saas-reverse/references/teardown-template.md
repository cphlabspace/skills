# SaaS Teardown — Report Template

Use this exact structure for Mode A teardowns. Every section is required; write "No public signal found" rather than silently dropping a section, so the reader knows the gap was looked for. Label claims **[fact]** / **[inference]** / **[estimate]** throughout.

---

# Teardown: {Product} — {research date}

## Executive summary
5 bullets max: what it is, who actually buys it, how it makes money, how strong the moat is, the one strategic takeaway for the reader.

## 1. Product & positioning
- One-sentence category and the positioning claim in their own words [fact]
- Core capability blocks (from docs, not marketing)
- Release cadence and direction of travel (last 6–12 months of changelog)
- Named competitors / who they compare themselves against

## 2. Ideal customer profile
- Marketed ICP (homepage language) vs. observed ICP (review-site job titles, company sizes) — call out any mismatch, it's usually the most interesting finding
- Segment: SMB / mid-market / enterprise, and evidence for the current upmarket or downmarket push

## 3. Pricing & packaging
| Tier | Price | Value metric | Key fences | Intended buyer |
|------|-------|--------------|-----------|----------------|

- Value metric and why it was chosen (what expansion behavior it captures)
- Free tier / trial design and what it says about the funnel
- Annual discount, "contact sales" threshold, enterprise fences (SSO, audit logs, SLA)
- Pricing history if Wayback shows changes — raised, restructured, or held?

## 4. Go-to-market motion
- Classification: PLG / sales-led / hybrid, with the signals that decide it
- Acquisition channels in evidence (SEO footprint, content, partner/marketplace listings, outbound headcount)
- Hiring signals: open roles by function and what they telegraph

## 5. Tech & team
- Stack signals (infra, frameworks, notable build-vs-buy choices)
- Headcount and trajectory; engineering vs. GTM split if visible
- Funding history and implied runway/pressure

## 6. Estimated economics
- ARR estimate as a range, from ≥2 independent methods (e.g. headcount × revenue-per-employee benchmark; review count × review-rate × ACV; funding-stage norms) — show the arithmetic and reconcile
- Implied ACV and rough customer count
- Growth signals (hiring pace, review velocity, traffic trend)

## 7. Moat & vulnerabilities
Rate each 1–5 with one line of justification: data gravity · integrations · workflow lock-in · network effects · brand/community · compliance/certifications.
Then: top 3 vulnerabilities (from review complaints, pricing resentment, segment gaps).

## 8. Strategic read
Tailor to why the user asked: compete with it, sell against it, partner, imitate, or buy it. 3–5 concrete implications, not platitudes.

## Confidence & gaps
- What's solid, what's inferred, what's modeled
- The single missing datum that would most change the conclusions
- Sources consulted (with dates) and sources that came up empty
