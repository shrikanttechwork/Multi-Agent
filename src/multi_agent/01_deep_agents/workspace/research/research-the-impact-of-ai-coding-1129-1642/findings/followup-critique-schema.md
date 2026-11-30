# Follow-up: does a "ResearchCritique schema" exist? (slug: followup-critique-schema)

## Bottom line
No `ResearchCritique` JSON schema, template, or field specification exists in this workspace, and no
publicly published schema by that name was found. The term appears only as a *label for a missing input*
inside the critic's own review file — it is not defined anywhere.

## Workspace evidence (searched first)
- The string `ResearchCritique` occurs in exactly two files, both under `/reviews`, and in both cases only as
  the name of a missing item, never as a definition:
  - `/reviews/critique_round_1.json` — `missing_topics: ["research_review_text", "ResearchCritique_schema_definition"]`;
    `additional_research_tasks: ["Provide the research review text to convert.", "Provide the ResearchCritique schema fields/format to populate."]`;
    feedback: "…the research review and the ResearchCritique schema definition were not included. Please paste the review and specify the schema fields (or confirm the expected JSON structure)."
    URL: file:///reviews/critique_round_1.json
  - `/reviews/approved_additional_research.json` — repeats the same two tasks and states explicitly that these
    "are inputs the reviewer must supply, not evidence gaps that web or academic researchers can close by searching."
    URL: file:///reviews/approved_additional_research.json
- A case-insensitive search for `schema` across the whole workspace returns hits only in those same two
  `/reviews` files. There is no `.json` schema file, no `$schema` key, no JSON Schema document, and no
  field list anywhere in `/reviews`, `/skills`, `/claims`, `/findings`, `/sources`, `/reports`, or `/plan.md`.
  URL: file:///claims/claims_and_evidence.json
- The four skill files (`/skills/academic-research/SKILL.md`, `/skills/evidence-verification/SKILL.md`,
  `/skills/report-writing/SKILL.md`, `/skills/web-research/SKILL.md`) define *prose* output conventions
  (sources JSON keys `{title, url, publisher, scope}`; findings as bullets followed by source URLs) but
  define no critique object and no `ResearchCritique` type.
  URL: file:///skills/
- `/plan.md` and `/request.md` contain no critique schema; the plan's only structured output is
  `/claims/claims_and_evidence.json` and `/reports/draft.md`.
  URL: file:///plan.md

## Open-web evidence (searched second)
- No source uses the identifier "ResearchCritique". Searches for the exact term returned only generic
  JSON Schema literature (e.g. "Foundations of JSON Schema", WWW '16; "Classical and Modern JSON Schema:
  A Tutorial", ACM Computing Surveys) — these define the JSON Schema *language*, not any critique object.
  URL: https://dl.acm.org/doi/10.1145/3859866
- Closest published analogues (none named ResearchCritique, none a drop-in specification):
  - Paper Circle (arXiv preprint) describes a "Critic" agent that "assigns scores for novelty, clarity, and
    significance" and emits JSON at each agent step — a critique *pattern*, not a published schema.
    URL: https://arxiv.org/html/2604.06170
  - Intent-aware Schema Generation and Editing for Literature Review Tables (arXiv preprint) uses JSON
    critique objects (`{"critique": ...}`, `{"model_feedback": ...}`) as feedback payloads — again a prompt
    format, not a named schema.
    URL: https://arxiv.org/pdf/2507.19521
  - Scientific Data (peer-reviewed) argues for machine-readable, schema-governed expressions of research
    findings, but proposes no critique schema.
    URL: https://www.nature.com/articles/s41597-025-04905-0
  - SciSchema.org (arXiv preprint) collects JSON Schema/SHACL schemas for scientific *process* descriptions,
    not for critiques of research output.
    URL: https://arxiv.org/html/2607.27955v1

## Assessment
- **Does a ResearchCritique schema exist?** No. Not in this workspace, and not as a public, citable
  specification under that name.
- **What does exist** is an implicit, de facto structure inferable from the critic's own output file
  (`approved`, `quality_score`, `missing_topics`, `unsupported_claims`, `missing_citations`,
  `contradictory_evidence`, `additional_research_tasks`, `feedback`). That is an observed instance, not a
  specification, and it is not authoritative.
- **Consequence for the critic's objection:** the objection is valid but not researchable. The schema is an
  input the reviewer must supply; no amount of searching can produce it. The correct handling is to disclose
  the gap or have the reviewer define the fields, not to cite a source.

## Gaps / limitations
- Only scholarly search was available in this run (no general web search tool), so a non-academic or
  vendor-documentation use of the name "ResearchCritique" cannot be fully excluded.
- No public standard for critique objects was located; absence of evidence here is strong for the workspace
  claim and moderate for the open-web claim.
