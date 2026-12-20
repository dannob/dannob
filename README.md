### Hi, I'm Dan 👋

Engineering leader who still ships. By day I'm **Director of Software Engineering at Elsevier**, leading content and data engineering and a new AI development team for content authoring. On nights and weekends I run **[Faint Signal Labs](https://faintsignallabs.com)**, an independent product lab for the quiet signals that move costs and investments.

#### Building at Faint Signal Labs

- **[CostCatchr](https://costcatchr.com)** tracks what US credit cards and bank accounts really cost (APR hikes, APY cuts, new fees) straight from official disclosures, with a public cost leaderboard, net-value calculators, a Cost Radar of recent changes, and an MCP server so AI assistants can query the data.
- **[HoldingsRisk](https://holdingsrisk.com)** monitors companies, funds and the vendors they depend on for investment risk: SEC filings across the S&P 500, outages and cyber incidents at critical service providers, and readiness for the NSA CNSA 2.0 post-quantum encryption deadlines.

Both run as TypeScript on Cloudflare Workers (Next.js, D1, Drizzle), built spec-first with AI-assisted development. AI reads the messy text; deterministic rules make the calls.

#### Using LLMs cheaply and verifiably

- **Code decides, the model reads.** The LLM only turns unstructured filings, disclosures and news into structured answers. Scoring, arithmetic and risk propagation are deterministic code, so every rating can be traced and re-run.
- **Questions, not essays.** Instead of free-form generation, each document gets a fixed set of yes/no and multiple-choice questions with probabilities. Code applies the cut-offs, which keeps outputs auditable and token counts small.
- **Only what needs judgment.** Only the filing types that carry risk news (8-Ks and late-filing notices) reach the model; everything else is handled by rules. Status checks read headlines and snippets, not whole articles, and each article is asked about once.
- **Measured before it ships.** A labeled evaluation set of real 8-K filings gates every rubric change (54 of 57 correct, zero false alarms), with answers cached so re-tuning costs nothing.
- **Cheap at scale.** Rating a full year of S&P 500 8-K filings (about 6,400 documents) costs about **$2**. Checking ongoing incidents against the news costs under **$1 a month**.
- **Fails safe and visibly.** Feature switches, dry runs before production writes, automatic retries, a circuit breaker that stops after repeated failures, rule-based fallbacks, and a count of anything that may have been missed.

#### Latest releases

<!-- releases:start -->
- **HoldingsRisk** · Dec 20, 2026 · [Faster pages](https://faintsignallabs.com/releases/#holdingsrisk-28)
- **CostCatchr** · Dec 19, 2026 · [More dependable updates](https://faintsignallabs.com/releases/#costcatchr-77)
- **HoldingsRisk** · Dec 19, 2026 · [Live SEC updates restored](https://faintsignallabs.com/releases/#holdingsrisk-27)
- **HoldingsRisk** · Dec 19, 2026 · [Ongoing incidents rechecked automatically](https://faintsignallabs.com/releases/#holdingsrisk-26)
- **HoldingsRisk** · Dec 19, 2026 · [Plain-English filing summaries](https://faintsignallabs.com/releases/#holdingsrisk-25)

[All releases](https://faintsignallabs.com/releases/) · [RSS](https://faintsignallabs.com/feed.xml)
<!-- releases:end -->

#### Background

- **Elsevier** (2014 to now): led the launch of **Sherpath AI**, a conversational learning platform for nursing students and faculty, and AI item generation in the assessment authoring platform. Moved teams to spec-driven, AI-assisted delivery. Earlier, led Clinical Solutions mobile and built **ClinicalKey for iOS**.
- **Penn Mutual** (2002 to 2014): enterprise architect and lead security architect for core business systems.
- **Bank One** (1998 to 2002): application architect for the credit card website, including Verified by Visa and partner single sign-on.
- Inventor on **[US Patent 10,817,582](https://patents.google.com/patent/US10817582B2/en)** (2020): augmented-reality learning links for printed books, read with a phone camera.
- Technical reviewer for *Mule in Action, Second Edition* (Manning).

**Focus:** AI content authoring · agentic workflows · spec-driven development · TypeScript · Cloudflare

[LinkedIn](https://www.linkedin.com/in/dandbarber) · [faintsignallabs.com](https://faintsignallabs.com) · [Releases](https://faintsignallabs.com/releases/)
