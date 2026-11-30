# Findings — Scholarly dimension: AI coding assistants, developer productivity and jobs (slug: dev-productivity-studies)

Consolidated by the Research Manager from the excerpts and source inventory returned by the Academic Researcher
(`/sources/academic-dev-productivity-studies-excerpts.md`, `/sources/academic_dev-productivity-studies.json`).
The Academic Researcher's search budget was exhausted before it could write its own findings file; the entries
below are built from the verbatim excerpts it saved, which are quoted directly from the papers.

## Overview
The scholarly evidence does not support a single "AI makes developers X% faster" number. The best-controlled
studies disagree in both magnitude and sign. A GitHub/Microsoft lab experiment found a 55.8% speed-up on one
narrow greenfield task (Peng et al. 2023), but the largest field evidence — three RCTs across 4,867 developers at
Microsoft, Accenture and a Fortune 100 firm — found a much smaller 26.08% increase in completed tasks, with one
of the three experiments showing a negative (though insignificant) point estimate (Cui et al. 2025). METR's 2025
RCT went further in the opposite direction: 16 experienced open-source developers working in mature repositories
they knew well took **19% longer** with AI tools. On jobs, the strongest causal-adjacent evidence is US payroll
data showing a **13% relative employment decline for early-career workers (ages 22–25)** in the most AI-exposed
occupations (Brynjolfsson, Chandar & Chen 2025) — a finding about *entry-level* work, not about total software
employment. Institutional analysis (ILO 2025) is exposure-based rather than causal, and no India-specific
scholarly study was located.

## 1. Productivity effect sizes
- **Peng, Kalliamvakou, Cihon & Demirer (2023), "The Impact of AI on Developer Productivity: Evidence from
  GitHub Copilot", arXiv:2302.06590.** Controlled experiment, 95 professional programmers recruited via Upwork,
  task = implement an HTTP server in JavaScript. Treatment group **completed the task 55.8% faster** than
  control. Notably, both groups *underestimated* the gain: treatment anticipated a median 35% gain, control 30%.
  *Credibility:* preprint, not peer-reviewed; single narrow greenfield task, short duration, online-recruited
  workers; authors affiliated with GitHub/Microsoft. Low external validity for enterprise maintenance work.
  URL: https://arxiv.org/abs/2302.06590
- **Cui, Demirer, Jaffe, Musolff, Peng & Salz (Feb 2025), "The Effects of Generative AI on High-Skilled Work:
  Evidence from Three Field Experiments with Software Developers".** RCTs at Microsoft, Accenture and an
  anonymous Fortune 100 company; **combined N = 4,867 developers**. Result: **26.08% increase (SE 10.3%) in
  completed tasks**; weekly pull requests **+26.08% (SE 10.3%)**, weekly commits **+13.55% (SE 10.0%)**, weekly
  builds **+38.38% (SE 12.55%)**. The authors explicitly note this is "substantially smaller than the 58%
  decrease Peng et al. (2023) find", reasoning that real-world coding tasks are less readily assisted and that
  "coding is only part of a software developer's job". Critically, **one of the three experiments produced a
  negative (statistically insignificant) point estimate**, and standard errors are "consistently large".
  *Credibility:* working paper, not yet peer-reviewed; Microsoft-affiliated authors; but the largest and most
  realistic field evidence available. This is the single most important study for the India question because it
  measures enterprise developers, not lab volunteers.
  URL: https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf
- **Becker, Rush, Barnes & Rein (2025), "Measuring the Impact of Early-2025 AI on Experienced Open-Source
  Developer Productivity", METR.** RCT: **16 developers, 246 tasks**, mature projects where developers averaged
  **5 years of prior experience** (repos averaging ~23,000 stars); tools = Cursor Pro with Claude 3.5/3.7 Sonnet.
  Finding: **developers took 19% longer with AI** — "AI makes them slower". A participant-reported 95% CI is
  approximately **[-40%, -2%]** (Domenic Denicola, https://domenic.me/metr-ai-productivity). The authors caution
  against over-generalising and note results are "consistent with small greenfield projects or development in
  unfamiliar codebases seeing substantial speedup". *Credibility:* preprint/working paper; very small N of
  developers; highly expert population in large mature repos — the opposite of a greenfield benchmark.
  URL: https://metr.org/Early_2025_AI_Experienced_OS_Devs_Study-paper.pdf
- **Synthesis of the three:** the effect of AI coding tools is strongly **context-dependent**. Speed-ups are
  largest on narrow, greenfield, unfamiliar-codebase tasks; they shrink or reverse for experts working in large,
  familiar, mature codebases. Any single headline percentage is misleading.

## 2. Task composition and skill effects
- Cui et al. (2025) show the mechanism is compositional: builds rise most (+38.38%), commits least (+13.55%),
  pull requests in between (+26.08%) — consistent with AI accelerating the inner loop (writing/building code)
  more than the outer loop (review, integration, shipping).
- The authors' observation that "coding is only part of a software developer's job" is the key limit on
  translating coding speed-ups into headcount effects.
- METR (2025) provides the clearest evidence on the **skill dimension**: gains accrue to developers in unfamiliar
  codebases and small projects, and disappear or reverse for high-familiarity experts. This implies AI compresses
  the advantage of *inexperience with a codebase* rather than the advantage of *seniority* per se.
- **Not established here:** no study in this evidence base directly measures AI's effect on code quality,
  review burden, or technical debt with a credible causal design. The Academic Researcher did not return
  verified excerpts on Dell'Acqua et al. (jagged frontier) or Brynjolfsson et al. (skill compression), so those
  are **not cited** in the report.

## 3. Institutional reports on employment
- **ILO (2025), "Artificial intelligence adoption and its impact on jobs", G20 Framework Working Group technical
  paper.** Finds clerical work is the most highly GenAI-exposed occupational group, with **24% of clerical tasks
  highly exposed and a further 58% medium-exposed**, and notes this makes women more exposed given their
  overrepresentation in clerical work. Also documents precarious conditions for AI-BPO/microtask data workers:
  an ILO–Thunderbird survey (2022–23) found only **50% of BPO data workers had access to paid holidays, 65% to
  sick leave, and 50% to maternity leave**. *Credibility:* institutional report; **exposure-based, not causal** —
  it measures task exposure, not realised job losses.
  URL: https://www.ilo.org/sites/default/files/2025-07/G20_ILO_Artificial%20intelligence%20adoption%20and%20its%20impact%20on%20jobs.pdf
- The ILO exposure index underlying this work is Gmyrek, Berg, Kamiński et al., "Generative AI and Jobs: A
  Refined Global Index of Occupational Exposure", ILO Working Paper 140 (2025) — cited within the G20 paper but
  **not independently read** by this desk.
- **ILO (2026), policy brief on AI and youth employment, Philippines.** The closest available analogue to an
  India/BPO-exposure analysis: GenAI exposure **exceeds 30%** in Regions III (Central Luzon) and IV-A
  (Calabarzon), both BPO hubs, with professional services showing high Gradient-4 exposure risk. *Credibility:*
  exposure-based, not causal; **no India equivalent was located**.
  URL: https://www.ilo.org/sites/default/files/2026-02/brief-AI-youth-employment-updated-philippines.pdf
- **Not established:** no OECD, World Bank, IMF, NBER, RBI or BIS analysis specific to Indian IT services
  employment was located and verified in this search.

## 4. Employment and earnings outcomes
- **Brynjolfsson, Chandar & Chen (2025), "Canaries in the Coal Mine? Six Facts about the Recent Employment
  Effects of Artificial Intelligence", Stanford Digital Economy Lab.** Using high-frequency ADP payroll data
  (>25 million US employees), finds that since widespread GenAI adoption, **early-career workers aged 22–25 in
  the most AI-exposed occupations experienced a 13% relative decline in employment**, after controlling for
  firm-level shocks, while less-exposed fields and more experienced workers in the same occupations remained
  stable or grew. Entry-level declines are concentrated in AI applications that **automate** work, with muted
  effects where AI **augments** it. Adjustments appear **more in employment than in compensation**.
  *Credibility:* working paper, not peer-reviewed; strong data (ADP administrative payroll) but the authors
  themselves caution that CPS cell sizes for young software developers are small (**26–53 per month**), so the
  software-specific estimate is noisy even though the aggregate pattern is robust.
  URL: https://www.rivista.ai/wp-content/uploads/2025/09/1756729755699.pdf
- This is the most directly relevant finding for the India question: the risk is concentrated at the **entry
  level**, which is precisely the segment Indian IT services has historically hired in volume (large fresher
  intakes). But the study is **US-only** and does not measure India.

## 5. Limitations
- **Measurement:** all three productivity studies measure short-run output proxies (task completion time, PRs,
  commits, builds), not delivered business value, defect rates, or downstream maintenance cost.
- **Duration:** experiments run weeks, not quarters; they cannot capture learning curves, tool churn, or
  organisational adaptation.
- **Vendor affiliation:** Peng et al. (2023) is GitHub/Microsoft-affiliated; Cui et al. (2025) is
  Microsoft-affiliated. Both are transparent about this but it is a conflict of interest to note.
- **Sample size and selection:** METR has 16 developers; Peng et al. has 95 Upwork workers; both are small and
  non-representative. Brynjolfsson et al. has small CPS cells for young software developers.
- **External validity to India:** none of these studies covers Indian IT services work, which is characterised by
  distributed client-billed teams, heavy legacy maintenance, and time-and-materials contracts — conditions closer
  to METR's "mature repository" setting than to Peng et al.'s greenfield task. This cuts against assuming large
  Indian productivity gains.
- **Publication status:** every study in this evidence base is a preprint or working paper. None is peer-reviewed
  in the excerpts available.

## Conflicting / weak evidence
- **Direct contradiction on sign:** Peng et al. (+55.8% speed) and Cui et al. (+26.08% output) versus METR
  (−19%, i.e. 19% slower). These are not reconcilable into one number; they describe different task types and
  populations. The report must present the range, not a point estimate.
- **Magnitude gap:** Cui et al. explicitly flag that their real-world estimate is "substantially smaller" than
  the lab estimate, and that one of their three experiments had a negative point estimate.
- **Exposure vs. outcome:** ILO figures are task-exposure shares, not job losses. They are frequently misread as
  displacement forecasts; they are not.
- **Geography:** the employment-outcome evidence is US. Applying it to India is an inference, not a finding.

## Gaps
- No India-specific scholarly study of AI coding assistants and developer productivity or employment.
- No peer-reviewed version of any of the four core studies.
- No evidence on code quality, review burden, or technical debt with a causal design.
- No OECD/World Bank/IMF/RBI analysis of Indian IT services exposure.
- No study of AI coding agents (as opposed to autocomplete-style assistants) at enterprise scale — the evidence
  base is almost entirely about Copilot-style assistants, not autonomous agents.

## Sources
1. The Impact of AI on Developer Productivity: Evidence from GitHub Copilot. Peng, Kalliamvakou, Cihon, Demirer. arXiv:2302.06590, 2023. https://arxiv.org/abs/2302.06590
2. The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers. Cui, Demirer, Jaffe, Musolff, Peng, Salz. MIT Economics working paper, Feb 2025. https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf
3. Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity. Becker, Rush, Barnes, Rein. METR working paper, 2025. https://metr.org/Early_2025_AI_Experienced_OS_Devs_Study-paper.pdf
4. Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence. Brynjolfsson, Chandar, Chen. Stanford Digital Economy Lab working paper, 2025. https://www.rivista.ai/wp-content/uploads/2025/09/1756729755699.pdf
5. Artificial intelligence adoption and its impact on jobs. International Labour Organization, G20 Framework Working Group technical paper, 2025. https://www.ilo.org/sites/default/files/2025-07/G20_ILO_Artificial%20intelligence%20adoption%20and%20its%20impact%20on%20jobs.pdf
6. Policy Brief: AI and youth employment in the Philippines. International Labour Organization, 2026. https://www.ilo.org/sites/default/files/2026-02/brief-AI-youth-employment-updated-philippines.pdf
7. METR study participant account. Domenic Denicola. https://domenic.me/metr-ai-productivity
