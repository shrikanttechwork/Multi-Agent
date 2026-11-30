# Key excerpts — academic evidence on AI coding agents, developer productivity and jobs

## 1. Peng, Kalliamvakou, Cihon, Demirer (2023), "The Impact of AI on Developer Productivity: Evidence from GitHub Copilot", arXiv:2302.06590
URL: https://arxiv.org/abs/2302.06590

> "This paper presents results from a controlled experiment with GitHub Copilot, an AI pair programmer. Recruited software developers were asked to implement an HTTP server in JavaScript as quickly as possible. The treatment group, with access to the AI pair programmer, completed the task 55.8% faster than the control group."

> "Participants: 95 professional programmers recruited through Upwork, representing diverse backgrounds, education levels, and experience."

> "Both the treatment and control groups substantially underestimated the actual productivity gain (55.8%) from using Copilot: the treatment group anticipated a median productivity gain of 35%; the control group anticipated a median productivity gain of 30%."

Notes: single narrow greenfield task (HTTP server in JavaScript), short duration, recruited online workers; authors affiliated with GitHub/Microsoft. Preprint, not peer-reviewed.

## 2. Cui, Demirer, Jaffe, Musolff, Peng, Salz (Feb 2025), "The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers"
URL: https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf

> "This study evaluates the impact of generative AI on software developer productivity via randomized controlled trials at Microsoft, Accenture, and an anonymous Fortune 100 company. ... when data is combined across three experiments and 4,867 developers, our analysis reveals a 26.08% increase (SE: 10.3%) in completed tasks among developers with access to the AI-based coding assistant."

> "on average, the number of weekly pull requests made by developers increases by 26.08% (SE: 10.3%), the number of weekly commits increases by 13.55% (SE: 10.0%), and the number of weekly builds increases by 38.38% (SE: 12.55%)."

> "We note that this estimate is substantially smaller than the 58% decrease Peng et al. (2023) find for the time to complete a software engineering task in the lab ... It is perhaps unsurprising that the effect of the tool in real-world contexts is smaller than in the lab, since some types of coding tasks may be less readily assisted by Copilot. Additionally, coding is only part of a software developer's job."

> "because our initial analysis revealed that this experiment was the only experiment across the three in which we have a negative (though statistically insignificant) point estimate for Copilot's effect on productivity ..."

> "While standard errors are consistently large and the effect sizes differ across the three different companies ..."

Notes: field RCTs run inside firms as part of ordinary business; Microsoft-affiliated authors; working paper (not yet peer-reviewed). One of three experiments had a negative, statistically insignificant point estimate.

## 3. Becker, Rush, Barnes, Rein (2025), "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity", METR
URL: https://metr.org/Early_2025_AI_Experienced_OS_Devs_Study-paper.pdf

> "We conduct a randomized controlled trial (RCT) to understand how AI tools at the February–June 2025 frontier affect the productivity of experienced open-source developers. 16 developers with moderate AI experience complete 246 tasks in mature projects on which they have an average of 5 years of prior experience. Each task is randomly assigned to allow or disallow usage of AI."

> "Surprisingly, we find that when developers use AI tools, they take 19% longer than without—AI makes them slower."

> "The slowdown we observe does not imply that current AI tools do not often improve developer's productivity—we find evidence that the high developer familiarity with repositories and the size and maturity of the repositories both contribute to the observed slowdown, and these factors do not apply in many software development settings. For example, our results are consistent with small greenfield projects or development in unfamiliar codebases seeing substantial speedup from AI assistance."

> "We caution readers against overgeneralizing on the basis of our results."

Participant account (Domenic Denicola, https://domenic.me/metr-ai-productivity): "N = 246 tasks, 95% confidence interval ≈ [-40%, -2%]".

Notes: small N of developers (16), highly expert population, mature large repos (23,000 stars average), tools = Cursor Pro with Claude 3.5/3.7 Sonnet. Preprint/working paper, not peer-reviewed. Authors discuss three competing hypotheses (RCT underestimates capability; benchmarks overestimate; complementary settings).

## 4. Brynjolfsson, Chandar, Chen (2025), "Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence", Stanford Digital Economy Lab
URL: https://www.rivista.ai/wp-content/uploads/2025/09/1756729755699.pdf

> "We find that since the widespread adoption of generative AI, early-career workers (ages 22-25) in the most AI-exposed occupations have experienced a 13 percent relative decline in employment even after controlling for firm-level shocks. In contrast, employment for workers in less exposed fields and more experienced workers in the same occupations has [remained stable or grown]."

> "Third, entry-level employment has declined in applications of AI that automate work, with muted effects for those that augment it."

> "Fourth, these employment declines remain after conditioning on firm-time effects, with a 13% relative employment decline for young workers in the most exposed occupations."

> "Fifth, these labor market adjustments are more visible in employment than in compensation."

> "The CPS includes between 26 and 53 young software developers aged between 22 and 25 per month over our sample period."

Notes: high-frequency administrative payroll data from ADP (largest US payroll provider, >25 million employees). Working paper, not peer-reviewed. Authors caution that ACS data should be used to cross-check; CPS cell sizes for young software developers are small (26–53 per month).

## 5. ILO (2025), "Artificial intelligence adoption and its impact on jobs", G20 Framework Working Group technical paper
URL: https://www.ilo.org/sites/default/files/2025-07/G20_ILO_Artificial%20intelligence%20adoption%20and%20its%20impact%20on%20jobs.pdf

> "It also found that the broad occupational group of clerical work was the most highly exposed to GenAI, with 24 per cent of clerical tasks categorized as highly exposed and another 58 per cent as medium-level exposed. Critically, this translates into women being potentially more exposed to the automating effects of GenAI as they are overrepresented in clerical work globally."

> "new analysis has sought to refine the assessments of occupational exposure to GenAI, identifying four progressive gradients of impact based on ISCO-08 4-digit level occupations"

> "data labourers commonly carry out these types of tasks on microtask platforms or within artificial intelligence-business process outsourcing (AI-BPO) companies, where workers are exposed to precarious working conditions ... An ILO-Thunderbird survey of workers on microtask platforms and BPO companies between 2022 and 2023 finds that only 50 per cent of BPO data workers reported access to paid holidays, 65 per cent to sick leave, and 50 per cent to maternity leave."

Notes: institutional report (ILO), exposure-based (task-level) rather than causal employment estimates. Underlying index: Gmyrek, Berg, Kamiński et al., "Generative AI and Jobs: A Refined Global Index of Occupational Exposure", ILO Working Paper 140 (2025) — cited within this paper; not independently read here.

## 6. ILO (2026), Policy Brief on AI and youth employment, Philippines
URL: https://www.ilo.org/sites/default/files/2026-02/brief-AI-youth-employment-updated-philippines.pdf

> "The analysis is based on the global index of occupational exposure to GenAI presented in Pawel Gmyrek et al., 'Generative AI and Jobs: A Refined Global Index of Occupational Exposure', ILO Working Paper 140, 2025."

> "GenAI exposure exceeds 30 per cent in both Region III (Central Luzon) and Region IV-A (Calabarzon). The strategic location of Region III near NCR has helped shape its economy and the expansion of market services, including the BPO industry."

> "sectors such as professional services, real estate, and public administration show particularly high likelihood of Gradient-4 exposure risk."

Notes: closest available analogue to an India/BPO-exposure analysis (Philippines BPO), but exposure-based, not causal; no India equivalent was located in this search.
