### Hi, I'm Dan 👋

Engineering leader who still ships. By day I'm **Director of Software Engineering at Elsevier**, leading content and data engineering and a new AI development team for content authoring. On nights and weekends I run **[Faint Signal Labs](https://faintsignallabs.com)**, an independent product lab for the quiet signals that move costs and investments.

#### Building at Faint Signal Labs

- **[CostCatchr](https://costcatchr.com)** tracks what US credit cards and bank accounts really cost (APR hikes, APY cuts, new fees) straight from official disclosures, with a public cost leaderboard, net-value calculators, a Cost Radar of recent changes, and an MCP server so AI assistants can query the data.
- **[HoldingsRisk](https://holdingsrisk.com)** monitors companies, funds and the vendors they depend on for investment risk: SEC filings across the S&P 500, outages and cyber incidents at critical service providers, and readiness for the NSA CNSA 2.0 post-quantum encryption deadlines.

Both run as TypeScript on Cloudflare Workers (Next.js, D1, Drizzle), built spec-first with AI-assisted development. AI reads the messy text; deterministic rules make the calls.

#### From a general LLM to a decision LLM

I started by giving a general-purpose model the filing and asking it to pull out what mattered. It worked, but I couldn't always explain why something came back rated high, and I was paying for a lot of reading.

I moved to a decision model. It answers a short, fixed set of questions about each document with a probability for each, and my code makes the call. Before switching, I hand-labeled a set of real filings and tuned against it until the false alarms were gone.

Now a full year of S&P 500 filings costs about $2 to rate, and when something gets flagged I can show exactly why.

#### Latest releases

<!-- releases:start -->
- **HoldingsRisk** · Dec 26, 2026 · [Your own companies now show their full status](https://faintsignallabs.com/releases/#holdingsrisk-77)
- **HoldingsRisk** · Dec 26, 2026 · [Ask an AI assistant about your companies' risks](https://faintsignallabs.com/releases/#holdingsrisk-76)
- **HoldingsRisk** · Dec 25, 2026 · [Clearer label for write-downs](https://faintsignallabs.com/releases/#holdingsrisk-71)
- **HoldingsRisk** · Dec 25, 2026 · [Alerts from quarterly and annual reports](https://faintsignallabs.com/releases/#holdingsrisk-69)
- **HoldingsRisk** · Dec 25, 2026 · [More breached companies in Sector Health](https://faintsignallabs.com/releases/#holdingsrisk-67)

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
