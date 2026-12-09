---
name: signal-prospect-research
description: Find and verify company or person signals, check company fit, and identify relevant people with minimal public-source enrichment. Use for prospect discovery and research, not experiment methodology selection or message sending.
---

# Signal prospect research

## Boundary and inputs

Use the selected methodology and experiment. `audienti-methodology`, when selected, owns experiment design and interpretation. This skill owns external evidence collection and minimal person research. It can also run independently from a clear research brief.

Read existing records and progress before repeating work. Obtain the premise, company criteria, candidate roles and relevance, signal questions, freshness and batch limits from the brief. Normalize casual input. Ask only for missing decisions that change the research. Do not silently redefine the audience to make a candidate fit.

In a standalone session, return findings without writing to external systems unless authorized. In an Exo workspace, an instruction to research and save prospects includes writeback through its supported records workflow. Honor existing workspace authorization instead of repeatedly asking permission. This never authorizes outreach or paid services.

For portable agent-to-agent use, return the structured form in
[the output contract](references/output-template.md). Caller-supplied experiment,
company and person references are opaque local identifiers; they need not be CRM
IDs. Exora or another CRM consumes the result through its own integration. Do not
require Exo workspace files, credentials or persistence to complete research.
With supplied evidence only, label its origin and do not claim a live source check.

## Signal definition

Use [signal shape](references/signal-shape.md). Each question has company or person scope, a match rule and observation methods. Split a mixed-scope question into separate questions. For multiple signals, evaluate any/all against the same target. Never combine unrelated people's evidence to satisfy an all rule.

Record yes, no or unknown with source URLs, observation date and event date when known. An inaccessible page or unsuccessful search is unknown, not no. Distinguish the event date from the date you discovered it. A job listing proves neither incremental headcount nor pain or intent.

## Find and check companies

Start with public primary evidence: company sites, employer-linked vacancies, announcements and public statements. Use the host's available search and browser tools. Additional providers are optional. Do not require credentials or bulk scraping just because several profile URLs exist.

For company signals, check the company's audience criteria and company evidence first, then find relevant people there. For person signals, verify that person's evidence and separately check their employer against company criteria. Keep the two evaluations separate.

A company result includes stable identity, each material fit criterion (met, not met or unknown), signal answer and evidence, counterevidence and remaining uncertainty. GTM headcount is not sales headcount. A search result snippet or a profile URL alone does not verify a current title. Prefer dated first-party role evidence and corroborate older evidence when current role matters. Preserve conflicting sources and mark unresolved conflicts.

Use the optional [tool recipes](references/tool-recipes.md) only when the relevant connector is available and its use is authorized. Verify current tool schemas before calling. Do not guess browser/account identity or bypass access restrictions. Continue public research when it remains useful.

## Identify people and minimally enrich

Resolve the people-per-company ceiling from an explicit experiment override, otherwise the workspace setting, otherwise five. Usually seek more than one relevant perspective. Return fewer if evidence is weak, and count existing candidates before adding more.

For each person, establish only what changes the next decision:

- Stable identity and current employer.
- Current role or clearly labeled uncertainty, with supporting sources and dates.
- Why their actual responsibilities might give them knowledge of the signal's situation.
- The relevant company/person signal reference and a reason a conversation could be useful.
- Known public profile or contact channels, without guessing URLs or email addresses.
- Fit verdict, evidence confidence, unresolved gaps and a useful question for later validation.

Do not assign informant, champion, buyer, budget ownership or willingness to talk before interaction. People are candidates to learn from. A senior title is not automatically the best route. Account for company size, role changes and distance from the work.

Stop enrichment when identity, relevance and a supported next question are clear enough for review. More data is not a goal. If a material fit criterion remains unknown, mark the candidate provisional and surface the precise decision or evidence needed. Do not label them qualified or ready to send.

## Assess the result

Use [the scoring rubric and executable calculator](references/assessment.md). Save the evidence-based bands, then let code compute the score and compare it to the configured cutoff. Act on the resulting disposition without per-prospect approval. Unknown details lower confidence rather than automatically creating a human decision.

## Save and hand off

Use [the output template](references/output-template.md). In an authorized workspace, save facts and evidence in its canonical records with stable identities and deduplication keys, then summarize. Link people to their company and the relevant signal. Keep company evidence attached to the company, rather than duplicating it for each person. Preserve sources and inspection conflicts.

Record progress: completed checks, record references, unresolved gaps and next action. Report observed facts separately from hypotheses. If no credible match exists, return that result and what remains unknown. Do not pad the batch or declare the premise false from a failed search.

This skill ends with research ready for review. It does not draft outreach sequences, send messages, buy data or create a schedule.
