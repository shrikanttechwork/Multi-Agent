# AI coding agents/assistants: measured productivity, employment effects and enterprise adoption

Slug: adoption-productivity-evidence. Scope requested: global evidence with India relevance, 2022-2025.
Evidence gathered via scholarly search only (5 queries, no page extraction available). Effect sizes below are as
reported in abstracts/snippets; where a paper is future-dated or unverifiable, it is flagged.

## Q1. What is measured about AI coding assistant productivity

- **Peng et al. (2023), "The Impact of AI on Developer Productivity: Evidence from GitHub Copilot"** — design: controlled
  experiment (RCT-style, GitHub Classroom, participants recruited via Upwork); task: implement an HTTP server in
  JavaScript. Effect: treatment group completed the task **55.8% faster**; participants in both arms self-estimated only
  ~35% gains (underestimation of revealed productivity). Venue: arXiv preprint 2302.06590 (Microsoft Research/MIT/Princeton),
  not peer-reviewed at time of indexing. Caveat noted by later work: reliance on GitHub Classroom and Upwork recruitment
  limits generalisability to enterprise settings. https://arxiv.org/abs/2302.06590
- **Ziegler et al., "Measuring GitHub Copilot's Impact on Productivity"** — design: observational telemetry (acceptance
  rate, "daily productivity" measures) plus randomised survey of GitHub Copilot users; peer-reviewed in
  *Communications of the ACM*. Key result: first study linking usage telemetry to self-reported productivity/happiness;
  acceptance rate alone is a poor proxy for value (acceptance rates and completions vary by language, objective, time of
  day). https://cacm.acm.org/research/measuring-github-copilots-impact-on-productivity
- **METR RCT (Becker et al., 2025), "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer
  Productivity"** — design: within-developer RCT, **16 experienced OSS developers, 246 tasks** (avg 2.0 hours) on mature
  repositories (avg 23,000 stars) they contribute to regularly (~5 years prior experience); AI allowed vs disallowed per
  task; tools used were Cursor Pro with Claude 3.5/3.7 Sonnet. Effect: **tasks took 19% longer with AI** (i.e. a
  slowdown), versus developer forecasts of −24% and post-hoc beliefs of −20%, and expert forecasts of −39% (economists)
  and −38% (ML researchers). Authors tested 20 candidate explanations and could not fully rule out experimental
  artefacts. Venue: arXiv preprint 2507.09089 / METR. https://arxiv.org/abs/2507.09089
- **Enterprise RCT (arXiv 2410.12944), "How much does AI impact development speed?"** — design: enterprise-based RCT
  (Microsoft/Accenture-affiliated authors) measuring time-on-task with vs without Copilot in a real enterprise; explicitly
  motivated by the limited generalisability of Peng et al. Reported context: Peng et al. 55.8% speedup; Cui et al. pooled
  three field experiments ≈**26% more tasks completed** (throughput, not time-on-task). https://arxiv.org/html/2410.12944v3
- **ZoomInfo Copilot trial (arXiv 2501.13282)** — design: two-week controlled trial, 15–29 Aug 2023, **126 engineers**,
  post-trial survey with 72 respondents (~57% response). Result: strong positive self-reports on security awareness, code
  quality and productivity; implementation friction from context management across codebases. Self-report based, not
  objective output measurement. https://arxiv.org/html/2501.13282v1
- **Longitudinal mixed-methods case study (arXiv 2509.20353)** — design: longitudinal real-world adoption study with
  commit-based output plus interviews. Result: **no dramatic change in commit-based output** after Copilot introduction;
  adopters were already among the more active developers (selection effect); persistent gap between perceived and
  measured productivity. https://arxiv.org/html/2509.20353v2
- **Secondary synthesis (arXiv 2605.01160, flagged future-dated/unverified)** — reports the range of controlled
  experiments as **21–56% task-level speedups**, and cites DORA 2024 (a 25% increase in AI adoption associated with a
  **7.2% decrease in delivery stability**), GitClear (doubling of code churn) and Uplevel (no significant gain). These are
  second-hand citations; the primary DORA/GitClear/Uplevel reports were not retrieved in this run.
  https://arxiv.org/html/2605.01160v1
- **Survey evidence (via CACM commentary, secondary)**: the 2025 Stack Overflow Developer Survey is reported as
  **16.3% of AI-tool users reporting increased productivity and 41.4% reporting little impact** — i.e. perception data
  is far more muted than the 55% RCT headline. https://cacm.acm.org/news/how-to-cross-the-ai-code-productivity-divide
- **Enterprise survey (arXiv 2601.20112, future-dated/unverified)** — 57 industry developers surveyed May 2025 inside one
  tech company, plus a review of 35 prior user surveys; reports a workflow shift to "AI-centric" work (more reviewing,
  less writing) and heavier reliance by less experienced developers. https://arxiv.org/html/2601.20112v1
- **Enterprise "2x mandate" longitudinal study (arXiv 2607.01904, future-dated/unverified)** — frames the literature as
  point-in-time and of mixed sign (21–56% speedups in controlled tasks; 19% slowdown for experienced OSS developers; no
  significant change in a public-sector study; ~40% more PRs in heaviest-usage weeks in a within-engineer study).
  https://arxiv.org/html/2607.01904v2

## Q2. Enterprise adoption rates of AI coding tools (incl. India GCCs / IT services)

- **World Bank (institutional report, region-specific)** — India's GCC ecosystem comprised **2,117 centres, 2.36 million
  professionals, US$98.4 billion revenue in FY2026** (citing Zinnov/NASSCOM 2026); India exported ~US$200bn in ICT
  services in 2025. The report states there is **"little evidence so far that AI has undermined India's broader
  services-export model"**, but flags that productivity gains could be passed to clients as lower prices and that routine
  service activities remain exposed to automation — pointing to **restructuring rather than aggregate contraction**.
  https://documents1.worldbank.org/curated/en/099455510022634209/txt/IDU-26df18db-fc2b-4e0b-91ed-be8ced3d9bce.txt
- **World Bank, "Labor Market Implications of AI Adoption in South Asia" (institutional report, region-specific)** —
  cites the Brynjolfsson-Li-Raymond customer-support result (**14% productivity gain, concentrated among novice and
  low-skilled workers**) as the reference point for South Asian labour-market exposure. This is a global study used as
  context, not India-specific measurement. https://openknowledge.worldbank.org/bitstreams/a6e15c66-daaa-4c9f-80d5-65951eea2cc5/download
- **Enterprise spend/vendor-share evidence (arXiv 2609.31622, future-dated/unverified)** — AI-assisted software
  development described as a ~**US$4bn enterprise spend category**, with Anthropic at 54% share; Claude models at 42% of
  developer usage vs OpenAI 21% at mid-2025; 81% of Global 2000 firms run three or more model families. Global, not
  India-specific. https://arxiv.org/html/2609.31622v1
- **Gap:** no peer-reviewed or institutional study retrieved that quantifies **AI coding-tool seat penetration inside
  Indian IT-services firms or India-based GCCs** (e.g. % of billable developers with Copilot/Cursor licences, or
  utilisation-linked pricing effects). NASSCOM/Zinnov primary reports were not retrievable through scholarly search.

## Q3. Junior vs senior tasks and the entry-level squeeze

- **Hoffmann et al. (2025), cited in arXiv 2605.23135** — access to GitHub Copilot **shifted effort toward core coding
  activities and away from peripheral project-management tasks, with effects strongest among less experienced
  developers**. https://arxiv.org/html/2605.23135v2
- **Cui et al. (2025) pooled field experiments** — increases in completed tasks overall, **largest gains among less
  experienced developers** (as summarised in the same longitudinal study). https://arxiv.org/html/2605.23135v2
- **Bhatta, "Is There a Junior Penalty?" (SSRN working paper)** — design: analysis of U.S. public data (Indeed postings,
  CPS microdata, Stack Overflow survey) through mid-2026. Results: software-development postings **fell 54% after
  ChatGPT's release** (largest of 41 Indeed occupational categories), but **58% of the fall from the 2022 peak predates
  the release**; software-developer employment kept growing; **no age-composition shift** relative to 222 other
  occupations; occupational wage distribution compressed; only an opt-in developer survey shows a widening junior–senior
  pay gap. Conclusion: evidence supports a **hiring squeeze, not yet an employment or wage penalty**.
  https://papers.ssrn.com/sol3/Delivery.cfm?abstractid=7469778&mirid=1
- **Adam, "AI-Assisted Development and the Reshaping of Junior Developer Roles" (SSRN working paper)** — design:
  systematic review of 47 empirical studies (2022–2025) plus Stack Overflow 2023–2025 data, ~35,000 entry-level job
  postings and hiring-manager interviews. Results: **entry-level SWE postings down 28% since 2022** while complexity
  requirements rose; **AI-tool proficiency named in 41% of junior postings**; bifurcation between "AI-native" and
  "AI-dependent" juniors. https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6409098
- **Copilot adoption and junior hiring composition (arXiv 2611.31083, future-dated/unverified)** — estimates that before
  Copilot, **72% of junior technical hires entered code-intensive roles; adoption reduces this to 52%**, while the role
  mix of experienced hiring is unchanged; the authors note this is striking given experimental evidence that novices gain
  most. https://arxiv.org/html/2611.31083
- **"Who Will Become the Next Senior?" (arXiv 2607.17067, qualitative, future-dated/unverified)** — documents
  "absorption of junior opportunities into senior workflows", loss of failure experiences that build competence, and
  explicitly cautions that a causal link between GenAI and junior-hiring decline is not established (entry-level
  conditions weakened in early 2022, before ChatGPT). https://arxiv.org/html/2607.17067v3

## Evidence strength assessment

- **Strong (multiple designs, converging):** AI assistants produce large task-level speedups on *well-specified,
  greenfield or isolated* tasks (21–56%), and gains are larger for less-experienced developers. Peer-reviewed support
  exists for the telemetry/perception link (CACM), but the headline RCTs are preprints.
- **Strong and contradictory:** on *mature, complex repositories* with experienced maintainers, measured speed can be
  negative (METR: +19% time). This is the single most methodologically rigorous study found (within-subject
  randomisation) but n=16 developers.
- **Moderate:** enterprise field evidence (Cui et al. ~26% throughput; enterprise RCT 2410.12944) — real settings, but
  preprint and vendor-adjacent authorship.
- **Weak / self-report only:** ZoomInfo, Stack Overflow, DORA-style surveys; perception and measurement diverge
  systematically (METR developers believed they were 20% faster while being 19% slower).
- **Weak for India:** only World Bank institutional material is region-specific, and it is macro/descriptive (GCC
  headcount and revenue, no AI-coding-tool penetration or measured productivity inside Indian firms). All effect sizes
  in Q1 and Q3 are **global (not region-specific)** and must not be presented as Indian measurements.
- **Caution:** several retrieved arXiv items carry 2026/2027-style identifiers and could not be verified as published;
  they are labelled "future-dated, unverified" and used only for framing, not as primary effect sizes.

## Gaps

1. No India-specific measured productivity estimate for AI coding assistants (no RCT or firm-level study in Indian IT
   services or GCCs was found).
2. No primary DORA 2024/2025, Stack Overflow 2024/2025, GitClear or Uplevel report retrieved — only second-hand
   citations; their figures should be re-verified at source.
3. No evidence on how Indian IT-services pricing models (time-and-materials vs fixed-price) transmit productivity gains
   to clients or to headcount.
4. No study isolating junior vs senior effects *within* Indian GCCs.
