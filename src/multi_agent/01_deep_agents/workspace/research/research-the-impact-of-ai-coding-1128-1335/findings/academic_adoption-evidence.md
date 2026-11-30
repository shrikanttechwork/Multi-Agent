# Rigorous evidence on AI coding agent adoption and employment/productivity effects

Scope: global evidence 2023–2026, with India-specific data where available.
Method: scholarly search only (5 queries). Full-text page extraction was NOT possible (no working page-extraction path for URLs), so several figures below are taken from abstracts/snippets and from secondary papers that cite the primary work. Every such case is flagged.
Labels: [peer-reviewed] / [preprint] / [working paper] / [institutional report]; [global] or [region-specific].

## 1. Causal and quasi-experimental productivity evidence

### Peng et al. (2023) — GitHub Copilot controlled experiment [preprint, global]
- Design: controlled experiment; random assignment of recruited developers to Copilot access vs. control. Task = implement an HTTP server in JavaScript as fast as possible.
- Sample: 166 offers sent, 95 developers accepted, randomised 45 treated / 50 control; 35 per group completed task and survey. Recruitment channel (Upwork/GitHub Classroom-type) is described as limiting generalisability by the Google RCT below.
- Effect: treated group completed the task **55.8% faster**. Heterogeneity reported as larger gains for less-experienced (and, per OECD's summary, older) programmers.
- Venue/URL: arXiv 2302.06590 — https://arxiv.org/abs/2302.06590
- Caveat: single narrow greenfield task, non-enterprise sample.

### Google enterprise RCT (2024) — "How much does AI impact development speed?" [preprint, global]
- Design: enterprise-based RCT inside Google; time on a complex enterprise task with vs. without AI assistance.
- Sample: reported as **96 full-time Google engineers** (figure as summarised in a secondary arXiv survey; primary text not extracted — unverified).
- Effect: **~21% reduction in time on task** with AI assistance.
- Venue/URL: arXiv 2410.12944 — https://arxiv.org/html/2410.12944v2
- Note: the paper itself flags that Peng et al.'s setting limits generalisability to real enterprise work.
- Secondary source for the 96-engineer / 21% figures: https://arxiv.org/html/2605.20456v1 [preprint, global]

### METR RCT — Becker, Rush, Barnes & Rein (2025) [preprint, global]
- Design: within-developer RCT; each real task randomly assigned to allow or disallow AI use; measures actual completion time.
- Sample: **16 experienced open-source developers, 246 tasks** (mean 2.0 hours), on repositories they regularly contribute to (avg ~23,000 stars).
- Effect: allowing AI **increased completion time by 19%** (slowdown). Developers *forecast* a 24% speedup beforehand and *post-hoc estimated* 20% — a large perception–reality gap.
- Venue/URL: METR / arXiv 2507.09089 — https://arxiv.org/pdf/2507.09089
- Caveat: expert developers, familiar mature repos, early-2025 tools (e.g., Cursor Pro); does not test novices or unfamiliar codebases.

### Cui et al. (2024/2025) — pooled field experiments, GitHub Copilot [preprint/working paper, global]
- Design: three field experiments with professional developers given randomised Copilot access, pooled.
- Effect: **26.08% increase in completed tasks/pull requests** (reported); accompanying secondary summaries mention developer-level gains in a large firm sample.
- Evidence route: figures as reported in https://arxiv.org/html/2411.01067v1 [preprint, global]. Primary paper, sample sizes and firm identities **not verified (gap)**.

### Okta field study — "Beyond the Hype: The Efficiency-Throughput Gap with GitHub Copilot" [peer-reviewed, global]
- Design: multi-method field study embedded in a real corporate Copilot rollout (not a lab trial).
- Sample: engineering organisation of Okta, Inc. (US enterprise software firm); exact N not in retrieved text.
- Effect: improved **engineer sentiment and reduced working hours**, but **no immediate quantifiable organisational throughput gain** — documented "efficiency–throughput gap".
- Venue/URL: Communications of the ACM — https://cacm.acm.org/research/beyond-the-hype-the-efficiency-throughput-gap-with-github-copilot

### Longitudinal mixed-methods Copilot case study [preprint, global]
- Design: longitudinal mixed-methods case study; commit-based output metrics plus interviews/perceptions.
- Effect: **no dramatic change in commit-based output** after Copilot introduction; adopters were **already more active developers beforehand** (selection effect); many nonetheless *perceived* a productivity boost.
- URL: https://arxiv.org/html/2509.20353v2

### Observational dose-response study of Copilot usage [preprint, global]
- Design: within-engineer panel with two-way and week fixed effects plus a falsification battery; explicitly states only a randomised experiment identifies the causal effect.
- Effect: the same engineer completes **~40% more PRs** in higher-usage weeks.
- URL: https://arxiv.org/html/2606.00438v1
- Caveat: associational; usage intensity is endogenous.

### DORA (Google Cloud) 2024 [institutional survey, global — via secondary citation only]
- Design: large practitioner survey (reported n ≈ 3,000).
- Effect: a **25% increase in AI adoption** was associated with a **~7.2% decrease in delivery stability** and a ~1.5% change in throughput.
- Evidence route: summarised in https://arxiv.org/html/2605.01160v1 [preprint, global]. **DORA primary report not retrieved; exact metric wording and intervals unverified (gap).**

### Code-quality / churn analytics [industry data, unverified at source, global]
- GitClear, **153 million changed lines**: projected doubling of code churn by 2024 and reduced code reuse.
- Uplevel Data Labs: higher bug rate, constant throughput.
- Both reported only via https://arxiv.org/html/2605.01160v1 [preprint summarising industry data]. Treat as industry analytics, not peer-reviewed.

### Adoption and perceived effects from surveys [global]
- Liang et al. (2024): **410 developers (median 6 years experience), 57 countries**, across Copilot, Tabnine, ChatGPT, CodeWhisperer and proprietary tools; convenience/speed dominate motivation (e.g., 86% autocompletion). Via https://arxiv.org/html/2601.20112v1 [preprint, global].
- Literature consensus range in that review: **12–25% speedups**, with **up to about one third of developers' code written with AI help**.
- Weisz et al. (2025): IBM watson Coding Assistant, **669 users** surveyed + usability testing (15); gains **unevenly distributed**; **code understanding** was the top use case, ahead of code generation. Same review URL.
- Stack Overflow 2025 Developer Survey (via CACM commentary): **16.3%** of AI-using developers reported increased productivity; **41.4%** reported little productivity impact — https://cacm.acm.org/news/how-to-cross-the-ai-code-productivity-divide [commentary; primary survey not retrieved].

### Institutional synthesis [institutional report, global]
- OECD (2025), *The effects of generative AI on productivity, innovation and entrepreneurship*: cites the Copilot **56%** speedup, notes larger gains for less-experienced programmers, and reports a quasi-experimental result that software start-ups using generative AI tools saw a **20% reduction in time-to-initial-funding**.
- URL: https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/06/the-effects-of-generative-ai-on-productivity-innovation-and-entrepreneurship_da1d085d/b21df222-en.pdf

### Peer-reviewed survey of AI coding agents [peer-reviewed, global]
- *From Code Completion to Agentic Development* (Data Science and Engineering, Springer) concludes independent randomised evidence is **more cautious** than vendor claims: gains concentrate on well-scoped, lower-context tasks; METR's slowdown "demonstrates that self-report and completion time can diverge, not that agents universally reduce productivity"; review/verification load is the main transmission channel; calls for experiments that measure implementation time, review time, defects and recovery separately.
- URL: https://link.springer.com/article/10.1007/s41019-026-00371-9

## 2. Enterprise adoption and skill composition

- **Share of code AI-written:** up to ~one third of developers' code (Liang et al. 2024, n=410, 57 countries) — https://arxiv.org/html/2601.20112v1 [global; secondary].
- **Most robust cross-design finding:** self-reported productivity gains are consistently larger than measured time/output gains (METR, Okta, longitudinal case study). Sources: https://arxiv.org/pdf/2507.09089 ; https://cacm.acm.org/research/beyond-the-hype-the-efficiency-throughput-gap-with-github-copilot ; https://arxiv.org/html/2509.20353v2 [global].
- **Skill composition:** work shifts toward **specification, review, verification and architecture** rather than code typing; gains are unequally distributed across users and teams. Sources: https://arxiv.org/html/2601.20112v1 ; https://cacm.acm.org/research/beyond-the-hype-the-efficiency-throughput-gap-with-github-copilot [global].
- **Gap:** I did not find a peer-reviewed, enterprise-representative *adoption rate* series (e.g., % of firms, seat counts, spend) in the scholarly literature; McKinsey State of AI and GitHub/Microsoft adoption telemetry were not retrieved. Adoption-rate claims in section 4 come from working papers citing industry data.

## 3. Net employment effects: substitution vs. augmentation, junior vs. senior

### Westby, Modestino & Cheng — "Generative AI and the Redefinition of Entry-Level Software Work" (IZA DP 18723) [working paper, global]
- Design: event study and difference-in-differences around ChatGPT's public release; near-universe U.S. online vacancy data (Lightcast).
- Effect: **14–15% relative decline in junior vs. senior software developer vacancies**, larger than in related technical occupations and **absent in mechanical engineering** (placebo). Shift-share decomposition: driven by **employers demanding more experience within the same job titles**, not by a changed title mix. Remaining junior vacancies shifted toward problem solving, communication, attention to detail — **not** AI-specific skills.
- URL: https://econpapers.repec.org/RePEc:iza:izadps:dp18723

### Bhatta — "Is There a Junior Penalty?" [working paper, global/US]
- Design: tests three task-based predictions in U.S. public data (Indeed postings; CPS microdata vs. 222 occupations; wage distributions).
- Effect: software-development postings **fell 54%** post-ChatGPT (largest of 41 Indeed categories), **but 58% of the fall from the 2022 peak predates the release**; software-developer **employment kept growing**; **no relative shift in age composition**; wage distribution compressed; a widening junior–senior pay gap appears only in an opt-in developer survey.
- Conclusion: a **hiring squeeze, not yet an employment or wage penalty**.
- URL: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7469778

### Fathallah — "The Steeper Slope" [working paper, global; normative]
- Design: synthesis + formal value-curve model.
- Claims: large tech employers cut new-graduate hiring by roughly half vs. pre-pandemic; firm-level evidence shows **junior employment falls at AI-adopting firms while senior employment holds steady**; AI uplift is decreasing in prior skill and AI compresses time-to-competence; seniority-biased hiring is privately rational but collectively erodes the senior pipeline.
- URL: https://papers.ssrn.com/sol3/Delivery.cfm?abstractid=6890100&mirid=1
- Caveat: theoretical/normative; its "uplift decreasing in prior skill" premise is in tension with METR's expert slowdown and with Peng et al.'s novice-benefit finding.

### Qualitative studies of the junior pathway [preprints, global]
- *Who Will Become the Next Senior?* — 14 semi-structured interviews (8 juniors, 6 seniors); documents absorption of developmental work; **explicitly cautions** that attributing junior-hiring decline to GenAI is hard because conditions in AI-exposed entry-level jobs began weakening in **early 2022, before ChatGPT's release** (citing Brynjolfsson et al. 2025). https://arxiv.org/html/2607.17067v1
- *Verification-Conditioned Use* — interviews with junior developers; the entry barrier rose as the differentiator moved "from writing to evaluating code"; seniors orchestrate agents; participants attribute the shift partly to AI, partly to a pre-existing hiring contraction. https://arxiv.org/html/2607.24606v1

## 4. India-specific evidence [region-specific]

### Panwar & Ahuja — "Efficiency Paradox: AI Adoption, Market Valuation, and Workforce Disruption in Indian IT" [working paper, India]
- Design: event study of **28 AI-related announcements** by TCS, Infosys, Wipro, HCL and Tech Mahindra, FY2020–FY2025; CARs vs. Nifty IT and Nifty 50, 200-day estimation window, placebo tests, cross-sectional regression.
- Effects: actionable AI disclosures earn significant **CARs of 2–5%**; simultaneously **fresher hiring declined ~70% between FY2022 and FY2024**, eliminating roughly **95,000 roles**.
- URL: https://papers.ssrn.com/sol3/Delivery.cfm?abstractid=6384258&mirid=1

### Singh — "The Agentic Squeeze" [working paper, India]
- Design: secondary analysis of industry-association reporting, quarterly disclosures of the five largest listed Indian tech services firms, background-verification screening statistics and national labour force surveys, FY22–FY26.
- Effects: AI tooling reportedly delivers **10–20% efficiency improvement** across the SDLC; industry revenue **USD 315bn**; revenue per employee at the largest five firms rose from **~USD 11,865 to ~USD 13,435 per quarter**; **net headcount growth slowed to ~2.3%**; fresher intake remains depressed; flagged dual-employment cases rose from **2,201 in all of 2024 to 2,900 in H1 2025**, ~90% in IT services.
- URL: https://papers.ssrn.com/sol3/Delivery.cfm?abstractid=7288658&mirid=1
- Caveat: the 10–20% efficiency figure is a *reported/industry* number, not measured; the paper's contribution is about distribution of gains, not causal effects.

### "Creation, validation, obsolescence" (Frontiers in Human Dynamics) [peer-reviewed, region-specific]
- Documents an **"ascending disruption" channel**: AI adoption by US/European clients reduces demand for outsourced services, affecting India (and the Philippines) **independently of those countries' own AI adoption rates**. Also documents realized displacement in BPO/IT services.
- Regional figures reported: India's annual IT hiring peaked at **400,000 in 2022** and fell to **~100,000 in 2024** (Xpheno staffing data) — a **75% contraction**, with **entry-level roles disproportionately hit**; **TCS, Infosys and Wipro collectively cut >80,000 positions over 2023–2025**; a **2025 NITI Aayog report co-developed with NASSCOM and BCG** projected AI-driven demand erosion from client countries could **eliminate up to 2 million positions** from India's **8-million-strong** tech and customer-experience workforce.
- URL: https://doi.org/10.3389/fhumd.2026.1815037
- Caveat: these are figures *cited within* the paper; Xpheno, company filings and the NITI Aayog/NASSCOM–BCG report were **not directly retrieved — medium confidence only**.

### Indian IT workforce context [peer-reviewed, region-specific]
- Delphi-validated thematic analysis with **24 Indian IT professionals** (12 male, 12 female; developers, DevOps, backend/frontend, UI/UX, IT support).
- Context: Indian IT ~**5.43 million professionals**, **USD 254bn** revenue FY2024 (NASSCOM 2024); notes a "noticeable slowdown in net hiring" per NASSCOM–BCG.
- URL: https://doi.org/10.1080/17482631.2025.2556445
- Caveat: qualitative; not an effect-size study.

### NASSCOM-linked projections (secondary citations only) [region-specific, weak sourcing]
- NASSCOM survey (via a 2024 journal article): Indian IT expected to add **~1 million AI-related jobs by 2025**; **80% of Indian IT firms intend to hire new AI talent** next year; AI could contribute **~USD 967bn** to India's economy by 2035. URL: https://doi.org/10.18231/j.jmra.2024.007
- NITI Aayog (2023) estimate reported second-hand: **43% of Indian BPO functions** and **23% of software-development roles** automatable. URL: https://pdfs.semanticscholar.org/87ba/641f28e8f64ec4d4ceb634d5e1a8a67370a6.pdf [low-tier journal; treat as a pointer to the primary NITI Aayog report, which was not retrieved].
- India enterprise AI adoption cited as **85%** (Singh et al. 2023) in https://arxiv.org/html/2508.16684v1

## 5. Evidence strength, limitations and gaps

Budget: 5 scholarly searches used; 1 page-extraction attempt **failed** (no URL fetch path), so **no full text was retrieved**. Figures come from abstracts/snippets and from secondary papers citing primaries; those cases are flagged inline.

- **Strongest evidence (multiple independent designs converging):** perception–reality gap — self-reported gains exceed measured gains (METR RCT, Okta field study, longitudinal case study). Causal gains exist but are highly context-dependent: large on greenfield/well-scoped tasks (Peng 55.8%, Google ~21%), negative or nil for experts on mature repos (METR −19% time, i.e., slowdown) and flat at organisation level (Okta, longitudinal).
- **Moderate evidence:** junior-vs-senior vacancy shift (IZA DiD, ~14–15%), but this is a *hiring* effect, not a measured employment or wage effect (Bhatta's counterweight: 58% of the posting decline predates ChatGPT; employment grew).
- **Weak / low-confidence evidence:** India-specific numbers. All India figures (fresher hiring −70%, IT hiring 400k→100k, >80,000 headcount reduction at TCS/Infosys/Wipro, up to 2m positions at risk) come from **working papers and secondary citations of Xpheno/NASSCOM/NITI Aayog data**, not from retrieved primary reports. NASSCOM's own projections are partly *optimistic* (1m AI jobs by 2025; 80% of firms hiring AI talent), which **conflicts** with the displacement figures — this contradiction is unresolved in the retrieved literature.
- **Gaps:** (1) no retrieved primary enterprise adoption-rate series (McKinsey State of AI, GitHub/Microsoft telemetry, NASSCOM surveys); (2) Cui et al. primary paper metadata and sample unverified; (3) DORA 2024 and Stack Overflow 2025 primary reports not retrieved; (4) NITI Aayog/NASSCOM–BCG 2025 projection known only second-hand; (5) **no India-specific RCT or firm-level quasi-experiment measuring AI coding tools' output effects on Indian developers was found**; (6) little evidence separating autonomous *agents* from autocomplete assistants.