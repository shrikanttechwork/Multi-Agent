# Research Plan: Impact of AI Coding Agents on Software Engineering Jobs in India

## Brief
Research the impact of AI coding agents (e.g. GitHub Copilot, Cursor, Claude Code, Devin, Codex-style agents) on
software engineering employment in India. Cover hiring trends, salary impact, company adoption, and credible
supporting evidence. Two dimensions only.

## Dimension 1 — India labour-market signals: hiring trends and salary impact
**Researcher:** web_researcher (slug: `india-hiring-salary`)
**Questions:**
1. What do Indian IT-services and product-company hiring data (Naukri JobSpeak, TeamLease, NASSCOM, LinkedIn,
   Foundit/Monster, Quess, Xpheno, staffing firms, company disclosures) show about entry-level vs senior
   software hiring volumes in 2023-2025?
2. What evidence exists on salary/wage effects — fresher pay, lateral hikes, pay for AI-adjacent skills
   (GenAI, ML, data engineering) vs traditional Java/testing/BPO-style roles?
3. What are the reported headcount and hiring plans of major Indian IT employers (TCS, Infosys, Wipro, HCLTech,
   Tech Mahindra, Cognizant India, Accenture India) and what do they attribute to AI?

**Scope:** India, 2022-2025 (latest available). Prefer primary/official data and named-industry-body reports.
**Evidence needed:** exact figures with units and dates, publisher, URL; distinguish measured data from forecasts.

## Dimension 2 — Company adoption and credible causal/quantitative evidence
**Researcher:** academic_researcher (slug: `adoption-evidence`)
**Questions:**
1. What rigorous studies (RCTs, field experiments, large firm-level studies) measure AI coding assistant /
   agent effects on developer productivity, task completion and skill composition?
2. What credible survey or institutional evidence documents enterprise adoption rates of AI coding tools,
   including India-specific adoption data (NASSCOM, Microsoft/GitHub, McKinsey State of AI, Stack Overflow)?
3. What do studies or institutional analyses say about net employment effects — substitution vs augmentation,
   junior vs senior developer demand, and offshoring/outsourcing exposure of Indian IT?

**Scope:** Global evidence with India-specific data where available, 2023-2025.
**Evidence needed:** study design, sample, effect sizes, publication venue, URL.

## Synthesis approach
- Combine Dimension 1 (market outcomes in India) with Dimension 2 (mechanisms and adoption evidence) to answer
  whether observed Indian hiring/salary shifts are plausibly attributable to AI coding agents.
- Explicitly separate: measured data vs survey self-reports vs forecasts vs vendor claims.
- Flag where India-specific evidence is thin and global evidence is being used as a proxy.

## Outputs
- `/findings/*.md` from each researcher
- `/claims/claims_and_evidence.json` — every claim with source URL and title
- `/reports/draft.md` — full-prose report with inline [n] citations
