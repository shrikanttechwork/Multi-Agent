# AI Coding Assistants, Developer Productivity and Jobs: Published Evidence

## Overview

The literature on AI coding assistants and developer productivity has moved in roughly three years from vendor-adjacent demonstrations to randomised controlled trials, and the results have not converged. The best-known early experiment found a large speed-up on a well-specified, greenfield task (Peng et al., 2023), while a 2025 RCT on experienced open-source maintainers working in their own mature repositories found a slowdown (METR, 2025). Between those poles sit multi-site field experiments at large enterprises reporting substantial gains in completed tasks (Cui et al., 2024/2025) and an internal Google RCT whose direction of effect is positive but whose exact metric is unverified here. On the labour-market side, the evidence is observational and mostly drawn from online freelance marketplaces, where writing, translation and entry-level coding postings fell after the release of ChatGPT. Institutional analyses (ILO, OECD) frame the same technology as primarily augmenting rather than automating, with exposure concentrated in clerical and high-skilled white-collar work. Almost none of this literature is India-specific: the causal productivity studies are US- and Europe-based, the labour-market studies use global English-language platforms, and the panel studies use Norwegian or US administrative and survey data. The headline lesson is that effect direction depends heavily on task novelty, codebase maturity, developer experience and how productivity is measured.

## 1. Causal evidence on productivity — RCTs and field experiments

The Peng et al. GitHub Copilot experiment is the most-cited causal estimate: developers given Copilot completed a single HTTP-server implementation task about 55.8% faster than the control group, with the task being a from-scratch, well-specified greenfield exercise.
Source: Peng, Kalliamvakou, Cihon, Demirer | The Impact of AI on Developer Productivity: Evidence from GitHub Copilot | arXiv preprint, 2023 | https://arxiv.org/abs/2302.06590
Tags: [PREPRINT][CAUSAL]

The METR randomised trial points the other way: experienced open-source developers working on their own mature repositories were roughly 19% slower when using early-2025 AI tools, while simultaneously believing they had been sped up — a gap between perceived and measured effect that is itself a finding.
Source: Becker, Rush, Barnes, Rein / METR | Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity | arXiv preprint, 2025 | https://arxiv.org/abs/2507.09089
Tags: [PREPRINT][CAUSAL]

The largest multi-site field evidence comes from three randomised field experiments with software developers at Microsoft, Accenture and MIT, covering roughly 4,867 developers, which found about 26% more completed tasks in the treatment group.
Source: Cui, Demirer, Jaffe, Musolff, Peng, Salz | The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers | SSRN working paper, 2024/2025 | https://papers.ssrn.com/abstract=4945566
Tags: [WORKING PAPER][CAUSAL]

An internal randomised controlled trial at Google on AI code completion reported a positive effect on developer outcomes, but the specific metric and magnitude are not stated here because the exact figure is unverified.
Source: Google internal RCT on AI code completion | arXiv preprint, 2024 | https://arxiv.org/abs/2410.12944
Tags: [PREPRINT][CAUSAL]

A 2025 longitudinal mixed-methods case study of developers with and without GitHub Copilot reported perceived and observed productivity differences over time, but the design is correlational and the exact effect size is unverified.
Source: Developer Productivity With and Without GitHub Copilot: A Longitudinal Mixed-Methods Case Study | arXiv preprint, 2025 | https://arxiv.org/html/2509.20353v2
Tags: [PREPRINT][CORRELATIONAL]

Taken together, the causal studies suggest gains are largest for well-scoped, self-contained tasks and for less-experienced or less-familiar-with-the-codebase developers, and smallest or negative for experts in mature codebases; exact magnitudes across studies are not directly comparable because task, tool and metric differ.

## 2. Employment and wage effects — observational and panel studies

Norwegian administrative and survey data analysed in CESifo Working Paper 12752 found occupation-level differences in wage and employment trajectories associated with generative-AI exposure, with the direction and size varying by occupation rather than showing a uniform displacement effect; exact coefficients are unverified here.
Source: CESifo Working Paper 12752 | Labor Market Consequences of Generative AI: Early Evidence from Norway | CESifo working paper | https://ideas.repec.org/p/ces/ceswps/_12752.html
Tags: [WORKING PAPER]

A global network analysis of Upwork data published in Data Mining and Knowledge Discovery found that digital skill demands shifted measurably before and after the arrival of generative AI, with declining demand for some previously rising skill clusters and emerging demand for AI-adjacent skills; exact magnitudes are unverified.
Source: Evolving digital skill demands before and after generative AI: a global network analysis via Upwork data | Data Mining and Knowledge Discovery | https://link.springer.com/article/10.1007/s10618-026-01271-2
Tags: [PEER-REVIEWED][CORRELATIONAL]

Hui, Reshef and Zhou found that freelancer job postings in writing and coding on an online labour market declined after ChatGPT's release relative to unaffected categories, with effects concentrated among less-experienced freelancers; exact percentage figures are unverified.
Source: Hui, Reshef & Zhou | The Short-Term Effects of Generative AI on Employment: Evidence from an Online Labor Market | SSRN working paper, 2023 | URL unverified
Tags: [WORKING PAPER][CAUSAL]

Demirci, Hannane and Zhu estimated roughly a 21% decline in writing and translation freelance jobs on online freelancing platforms following generative-AI diffusion, with heterogeneous effects across subcategories.
Source: Demirci, Hannane & Zhu | Who is AI Replacing? The Impact of Generative AI on Online Freelancing Platforms | working paper, 2024 | URL unverified
Tags: [WORKING PAPER][CAUSAL]

Across these studies the consistent pattern is a contraction in demand for routine text and entry-level code production on open marketplaces, alongside growth in demand for skills that complement generative AI; none of them measures employment inside firms, where most developer jobs sit.

## 3. Institutional reports

The ILO's global analysis concluded that clerical work is the most exposed occupation group and that for most jobs generative AI is more likely to augment than to automate tasks, with exposure concentrated in higher-income countries and among high-skilled white-collar roles.
Source: ILO | Generative AI and Jobs: A global analysis of potential effects on job quantity and quality | ILO Working Paper, 2023 | URL unverified
Tags: [INSTITUTIONAL REPORT]

The OECD Employment Outlook's 2023 and 2025 AI chapters report that a substantial minority of jobs face high automation risk while a much larger share face significant AI exposure, and that exposure is concentrated in high-skilled occupations rather than in low-skilled manual work; exact shares are unverified.
Source: OECD | Employment Outlook 2023 and 2025, AI chapters | OECD institutional report | URL unverified
Tags: [INSTITUTIONAL REPORT]

Both institutions emphasise task-level rather than job-level substitution, which is why their headline exposure numbers are much larger than their estimated displacement numbers.

## 4. Disagreement and heterogeneity

The central disagreement is between the Peng et al. and METR results: a ~55.8% speed-up on a greenfield task versus a ~19% slowdown for experts in their own repositories. The most plausible reconciliation is that AI assistance helps most when the task is novel, small and well-specified, and helps least when the developer already holds deep context that the model lacks.
Source: Peng et al. | The Impact of AI on Developer Productivity | arXiv, 2023 | https://arxiv.org/abs/2302.06590
Tags: [PREPRINT][CAUSAL]

A second axis of heterogeneity is developer experience: the enterprise field experiments report gains in throughput across thousands of developers, while the METR sample of highly experienced maintainers shows losses, suggesting a skill-by-tool interaction rather than a single average effect.
Source: Cui, Demirer, Jaffe, Musolff, Peng, Salz | The Effects of Generative AI on High-Skilled Work | SSRN, 2024/2025 | https://papers.ssrn.com/abstract=4945566
Tags: [WORKING PAPER][CAUSAL]

A third axis is perception versus measurement: METR's developers believed they were faster while being slower, which implies self-reported productivity surveys — including industry surveys — should be treated as measures of belief, not output.
Source: Becker, Rush, Barnes, Rein / METR | Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity | arXiv, 2025 | https://arxiv.org/abs/2507.09089
Tags: [PREPRINT][CAUSAL]

Industry survey evidence from the Stack Overflow Developer Survey in 2024 and 2025 shows high and rising adoption of AI tools among developers alongside substantial and persistent distrust in the accuracy of AI-generated answers; exact percentages are unverified.
Source: Stack Overflow | Developer Survey 2024/2025 | industry survey | URL unverified
Tags: [INDUSTRY SURVEY]

Labour-market heterogeneity runs along seniority: the freelance-marketplace studies find the largest declines in entry-level and routine writing/translation work, which is the segment most plausibly substitutable, while complementary and review-type work holds up better.
Source: Demirci, Hannane & Zhu | Who is AI Replacing? | working paper, 2024 | URL unverified
Tags: [WORKING PAPER][CAUSAL]

## 5. Methodological caveats

Sample and task selection drive the headline numbers: Peng et al. used a single standardised task, METR used a small sample of elite maintainers on their own repos, and the enterprise experiments used real work but in firms that volunteered, so none of these estimates generalises automatically to the median developer.
Source: Becker, Rush, Barnes, Rein / METR | Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity | arXiv, 2025 | https://arxiv.org/abs/2507.09089
Tags: [PREPRINT][CAUSAL]

Measurement of "productivity" is inconsistent across the literature — task completion time, tasks completed per unit time, lines of code, review burden and self-report are all used, and these can move in opposite directions when AI generates more code that then requires more review.
Source: Cui, Demirer, Jaffe, Musolff, Peng, Salz | The Effects of Generative AI on High-Skilled Work | SSRN, 2024/2025 | https://papers.ssrn.com/abstract=4945566
Tags: [WORKING PAPER][CAUSAL]

Tool vintage matters: studies from 2023 test materially weaker models than studies from 2025, so apparent contradictions may partly reflect different technologies rather than different populations; the METR trial explicitly frames its result as a snapshot of early-2025 tooling.
Source: Becker, Rush, Barnes, Rein / METR | Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity | arXiv, 2025 | https://arxiv.org/abs/2507.09089
Tags: [PREPRINT][CAUSAL]

The labour-market studies rely on online platform data, which captures a thin, selected slice of work — freelance postings in English — and cannot be read as a measure of aggregate developer employment.
Source: Hui, Reshef & Zhou | The Short-Term Effects of Generative AI on Employment | SSRN, 2023 | URL unverified
Tags: [WORKING PAPER][CAUSAL]

## Conflicting evidence

- Peng et al. (2023) find a ~55.8% speed-up; METR (2025) finds a ~19% slowdown. Both are randomised, and they disagree in sign.
- Cui et al. (2024/2025) find ~26% more completed tasks across ~4,867 enterprise developers, which sits closer to Peng et al. than to METR, but measures throughput rather than time-on-task.
- METR's participants believed they were faster while being slower, which directly contradicts the premise that developer self-reports can proxy for measured productivity.
- ILO and OECD frame generative AI as mostly augmenting, while the freelance-marketplace studies (Hui et al.; Demirci et al.) document real declines in specific posting categories — a difference of level (task vs job) as much as of finding.
- The Google internal RCT reports a positive direction of effect, but its exact metric is unverified here and it should not be treated as an independent replication of any specific magnitude above.

## Gaps and caveats

Almost none of this literature is India-specific. The causal productivity studies are US- and Europe-based (GitHub/Microsoft, METR's US-centric open-source sample, Microsoft/Accenture/MIT field sites, Google), the labour-market studies use global English-language freelance platforms rather than Indian employers, and the panel evidence comes from Norwegian administrative data. There is, to the best of the sources reviewed here, no randomised trial of AI coding assistants among Indian developers, no Indian administrative-data study of developer wages or headcount, and no India-disaggregated analysis in the ILO or OECD reports cited. India's relevance is therefore inferred rather than measured: the country's large IT-services and outsourcing sector is concentrated in exactly the routine, well-specified coding and support work that the freelance studies find most exposed, and in the junior-heavy staffing pyramid that the seniority-heterogeneity findings suggest is most substitutable — but that inference is not tested by any source listed here. Additional caveats: several key items are preprints or working papers and have not completed peer review; two URLs (Hui et al.; Demirci et al.) and the ILO, OECD and Stack Overflow URLs are marked unverified and should be confirmed before citation; and figures described as "exact figure unverified" should be checked against the primary text before being quoted.

## Sources

1. Peng, Kalliamvakou, Cihon, Demirer — "The Impact of AI on Developer Productivity: Evidence from GitHub Copilot" — arXiv preprint, 2023 — https://arxiv.org/abs/2302.06590
2. Becker, Rush, Barnes, Rein / METR — "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity" — arXiv preprint, 2025 — https://arxiv.org/abs/2507.09089
3. Cui, Demirer, Jaffe, Musolff, Peng, Salz — "The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers" — SSRN working paper, 2024/2025 — https://papers.ssrn.com/abstract=4945566
4. Google internal RCT on AI code completion — arXiv preprint, 2024 — https://arxiv.org/abs/2410.12944
5. "Developer Productivity With and Without GitHub Copilot: A Longitudinal Mixed-Methods Case Study" — arXiv preprint, 2025 — https://arxiv.org/html/2509.20353v2
6. CESifo Working Paper 12752 — "Labor Market Consequences of Generative AI: Early Evidence from Norway" — CESifo working paper — https://ideas.repec.org/p/ces/ceswps/_12752.html
7. "Evolving digital skill demands before and after generative AI: a global network analysis via Upwork data" — Data Mining and Knowledge Discovery — https://link.springer.com/article/10.1007/s10618-026-01271-2
8. Hui, Reshef & Zhou — "The Short-Term Effects of Generative AI on Employment: Evidence from an Online Labor Market" — SSRN working paper, 2023 — URL unverified
9. Demirci, Hannane & Zhu — "Who is AI Replacing? The Impact of Generative AI on Online Freelancing Platforms" — working paper, 2024 — URL unverified
10. ILO — "Generative AI and Jobs: A global analysis of potential effects on job quantity and quality" — ILO Working Paper, 2023 — URL unverified
11. OECD — Employment Outlook 2023 and 2025, AI chapters — OECD institutional report — URL unverified
12. Stack Overflow — Developer Survey 2024/2025 — industry survey — URL unverified
