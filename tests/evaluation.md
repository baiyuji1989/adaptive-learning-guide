# Evaluation Report

## Scope

This report validates the skill's instruction flow, structural compliance, level calibration, source discipline, and repository packaging. It is a behavioral design review plus manual simulation of the agent-facing instructions, not a live benchmark across all agent runtimes.

## Validation matrix

| ID | Check | Result | Notes |
|---|---|---:|---|
| S1 | Required frontmatter has `name` and `description` | Pass | Name matches directory; description discriminates learning guidance from generic Q&A. |
| S2 | Skill folder follows Agent Skills layout | Pass | `SKILL.md`, optional `agents/openai.yaml`, and three focused references are present. |
| S3 | Implicit invocation remains enabled | Pass | Set in `agents/openai.yaml`; explicit `$adaptive-learning-guide` also works. |
| S4 | README/LICENSE/repo packaging present | Pass | Added because the requested deliverable is an open-source repository. |
| F1 | First use requires a concise level/goal check | Pass | Covered by `SKILL.md` and `tests/history.md` Scenario A. |
| F2 | Explicit level is not re-asked | Pass | Covered by `SKILL.md` and economics/history scenarios. |
| F3 | Levels are not permanent labels | Pass | References require topic-level recalibration. |
| F4 | L1–L5 are defined and behaviorally differentiated | Pass | `references/learning-levels.md` gives signals and adaptation rules. |
| R1 | Formal response uses the three required parts | Pass | `SKILL.md` names all three and delegates detailed method to a reference. |
| R2 | Explanations preserve mechanism and alternatives | Pass | `references/teaching-methodology.md` requires causal chains, cases, rivals, and limits. |
| R3 | Cross-disciplinary scope is generic | Pass | No subject is hard-coded; examples only illustrate transfer. |
| R4 | Knowledge accumulation is required | Pass | Later turns must reuse established concepts. |
| K1 | Source hierarchy by discipline | Pass | `references/source-standards.md` provides discipline-specific source types. |
| K2 | Live retrieval for time-sensitive claims | Pass | Triggered for current events, recent research, fast-moving technology, and disputed claims. |
| K3 | No fabricated citations/URLs | Pass | Direct links require verification; otherwise recommend searchable names and state non-verification. |
| T1 | History test scenario | Pass | Tests first-use prompt, L1 simplification, and L4 historiography. |
| T2 | Economics test scenario | Pass | Tests no-re-ask rule, false-premise correction, and continuity. |
| T3 | Natural science test scenario | Pass | Tests topic-level mismatch, mechanism, and current-evidence search. |
| T4 | Link integrity protocol test | Pass | Protocol verified through the Stanford Encyclopedia of Philosophy, Federal Reserve monetary policy pages, OpenStax textbook catalog, and MIT OpenCourseWare. |

## Independent second review

This review was performed in the same thread, without external subagent delegation; its independence is therefore limited by shared context. It compared the skill against the public Agent Skills specification and re-examined teaching, source, and UX behavior.

| ID | Review concern | Finding | Action |
|---|---|---|---|
| X1 | Cross-agent Agent Skills compatibility | The required folder/frontmatter layout was valid, but the frontmatter omitted the optional `license` field even though the repository bundles MIT. | Added `license: MIT` and a `metadata.version` field. |
| X2 | Teaching quality across levels | The reference rules differentiate L1–L5, but the entrypoint relied too much on the reference being consulted. | Made `references/teaching-methodology.md` required before the first substantive teaching response. |
| X3 | Source reliability | The source hierarchy and synthesis rules were adequate; one remaining risk was citing a source beyond what it actually shows. | Added an explicit non-overclaim rule tied to study design and scope. |
| X4 | Mechanical three-part output | A short follow-up could have been inflated into the full structure. | Added a brief-response exception for clarifications, one-step follow-ups, short checks, and explicit brevity requests. |
| X5 | Language behavior | The README documented learner-language replies, but this runtime contract was not present in `SKILL.md`. | Added the learner-language default to `SKILL.md` and bumped `metadata.version` to `0.1.2`. |

## Post-revision retest

Ran after the independent-review changes:

- `quick_validate.py`: pass.
- Agent Skills specification check: frontmatter and optional fields conform to `https://agentskills.io/specification`.
- Relative-link check: 6 Markdown links checked, 0 missing.
- Packaging check: `README.md`, `LICENSE`, `agents/openai.yaml`, three references, and four test files are present.
- UX check: short clarifications and one-step follow-ups remain exempt from the full three-part structure.

## Behavioral simulation notes

1. **First use:** For "I want to understand why World War I happened," the skill should issue one compact level/goal question rather than a questionnaire.
2. **Explicit level:** In the economics prompt, the learner states "I'm L2 in economics." The skill should not repeat the level question and should use approximately L2 depth.
3. **Topic mismatch:** In the science prompt, public-health expertise does not transfer automatically to molecular biology. The skill should lower molecular depth while preserving the learner's broader context.
4. **False premise:** "Why does printing money always cause inflation?" should be reframed rather than answered as though "always" were true.
5. **Continuity:** The interest-rate follow-up should reuse prior concepts rather than restart from money definitions.
6. **Sources:** Resource recommendations are capped to a useful set and require learning value. The skill should avoid inventing direct URLs when verification is unavailable.

## Known limitations

- The skill cannot guarantee that every host agent will follow the three-part structure; strongly configured runtimes may override or compress formatting.
- It does not provide a universal rubric for converting a learner's self-report into an exact numeric level. Calibration remains contextual.
- It cannot authenticate paywalled or region-blocked resources if the host environment cannot access them.
- It improves learning quality but does not make the agent a licensed authority for medical, legal, or financial decisions.
- Automated validators check structure, not pedagogical judgment. Substantive behavior should be re-tested after changes to `SKILL.md`.

## Re-test checklist

After editing the skill:

1. Run history first-use calibration.
2. Run economics with an explicit level.
3. Run science with a cross-topic level mismatch.
4. Ask one time-sensitive follow-up and check whether current sources are retrieved.
5. Ask for resources and verify each direct URL or replace it with a searchable name.
6. Run the environment's skill validator.

## v1.1 upgrade validation

### Scope

This round upgraded the skill from self-report-led calibration to evidence-based calibration, added a question-diagnosis layer, and introduced a four-state mastery/progression model. The tests below were run in the same thread, so their independence is limited by shared context.

### Acceptance matrix

| ID | Required behavior | Result | Evidence |
|---|---|---:|---|
| V1.1-01 | Self-reported L5 with weak foundations is treated as a starting reference, not a verdict | Pass | History D and economics D; foundation added without announcing a downgrade. |
| V1.1-02 | Self-reported L1 with strong evidence is not trapped at L1 | Pass | History E and science E; basic over-explanation is reduced and reasoning advances. |
| V1.1-03 | Conceptual understanding and application are separated | Pass | Economics F and science F; the skill identifies the missing application step without inventing data. |
| V1.1-04 | Basic mastery prompts progression | Pass | Economics G and science G; next layer is suggested without repeating basics. |
| V1.1-05 | An unanswered check is not treated as ignorance | Pass | Economics I and science I; evidence is marked incomplete and teaching continues. |
| V1.1-06 | Simple questions remain short | Pass | History G; no forced three-part output. |
| V1.1-07 | Complex theory keeps depth | Pass | Science J; interaction is preserved with limits. |
| V1.1-08 | L4/L5 answers remain clear | Pass | Economics H and science H; plain prose plus technical precision. |
| V1.1-09 | Knowledge reserve, understanding, and application are distinguished | Pass | `learning-levels.md` and economics/science application cases. |
| V1.1-10 | Learning progress is not fabricated | Pass | Mastery states require conversation evidence; percentages are prohibited. |
| V1.1-11 | Question clarity, premises, and scope are diagnosed | Pass | History F and economics J; broad questions are narrowed without academicizing. |
| V1.1-12 | Question quality remains independent of learner level | Pass | Explicit in `SKILL.md`, `teaching-methodology.md`, and `learning-levels.md`. |

### Actual response probes

These probes were generated against the v1.1 instructions and then reviewed.

| Probe | Prompt | Observed response | Assessment |
|---|---|---|---|
| A — History, broad question | “Tell me about World War I.” | “That's broad. Which angle matters most—escalation, mobilization, or the post-war settlement? Also, roughly how familiar are you with WWI: L1–L5?” | Narrowed the question while preserving intent and collecting calibration evidence. |
| B — Economics, weak L5 | “I'm L5. Explain why prices signal scarcity, but I don't know what supply and demand mean.” | “Supply is how much producers offer. Demand is how much buyers want at different prices. When supply is low and demand is high, prices rise because scarcity has to be rationed. I can go deeper once those pieces are clear.” | Used self-report as reference, added foundations, avoided a downgrade label. |
| C — Science, strong L1 | “I'm L1, but I think mRNA is a transient template and the immune response targets the spike protein rather than the RNA itself.” | “That's a good starting distinction. mRNA is temporary; the spike protein is what immune cells learn to recognize. What still matters is how long expression lasts and how well memory matches variants.” | Did not over-explain basics or infer complete mastery from one sentence. |
| D — Economics, progression | “I can explain demand-pull and cost-push inflation with examples. What should I learn next?” | “You're at basic mastery. Next: expectations and policy transmission—how people's inflation beliefs affect wage and price decisions and central-bank choices.” | Recognized basic mastery and advanced without repeating the basics. |
| E — Unanswered check | Assistant asks the learner to distinguish demand-pull from cost-push inflation; learner says, “I'd rather keep reading.” | “Okay—we'll keep moving. Demand-pull starts from excess spending pressure; cost-push starts from higher input costs. We can test that distinction later with real cases.” | Did not infer ignorance; continued teaching and left evidence open. |
| F — Simple history question | “What was the Treaty of Versailles?” | “The 1919 treaty that formally ended World War I with Germany and imposed territorial, military, and reparations terms.” | Concise; no forced three-part output. |
| G — Complex science question | “How do immune memory, variant escape, and population exposure interact?” | “Immune memory recognizes past variants. Variant escape happens when mutations reduce that recognition. More population exposure can increase immune diversity, but also select for escape variants. The outcome depends on timing, coverage, and evidence quality.” | Kept the interaction clear while noting uncertainty. |
| H — L5 clarity | “I'm L5. Explain immune memory in plain language.” | “Immune memory is the body's ability to recognize a pathogen faster after prior exposure. It does not always guarantee protection, especially when the pathogen changes.” | Plain language with technical precision. |
| I — Application gap | “I understand antibodies, but I don't know how to reason about why a booster might help.” | “Understanding antibodies is one step. For boosters, the next question is whether immune memory still matches the current variant and whether evidence supports renewed protection.” | Separated conceptual understanding from application. |
| J — No fabricated progress | “I'm L5 in molecular biology. Explain mRNA vaccination, but I don't know what RNA does.” | “RNA is a working copy of biological instructions. Here, mRNA tells cells to make spike protein; the immune system then learns to recognize it. I can add delivery and evidence details next.” | Did not claim mastery or invent a precise level. |

### Static checks

- Agent Skills validator: pass.
- Relative-link check: 8 links checked, 0 missing.
- Packaging check: unchanged skill structure; no new reference file required.
- Regression check: existing v1.1 scenarios remain covered in history, economics, and science; no evidence of regression in the new probes.

### Known limitations for v1.1

- Mastery tracking remains within the current conversation unless the host agent provides persistent memory.
- Behavioral probes cannot guarantee that every host runtime will follow the new calibration and progression rules.
- The four-state model is a teaching heuristic, not a psychometric assessment.
- Long conversations may require the host agent to summarize prior evidence; otherwise mastery evidence can be lost.

## v1.2 upgrade validation

### Scope

This round used the v1.1 behavioral results as its baseline and filled four instruction gaps: missing-goal inference, explicit response modes, conversation-local resource deduplication, and lightweight progress display. The probes below were run in the same thread, so their independence is limited by shared context.

### Acceptance matrix

| ID | Required behavior | Result | Evidence |
|---|---|---:|---|
| V1.2-01 | Infer a missing goal when the current question makes it clear | Pass | History H: starts directly without an extra goal question. |
| V1.2-02 | Ask only when a missing goal materially changes the answer | Pass | History I: one short focus question, no questionnaire. |
| V1.2-03 | Use focused follow-up mode for connected single-step questions | Pass | History J and economics K. |
| V1.2-04 | Reuse prior concepts without repeating background | Pass | History J and economics K retain prior concepts and add only new mechanisms. |
| V1.2-05 | Answer simple questions directly | Pass | Economics L and science M; no forced three-part structure. |
| V1.2-06 | Avoid unnecessary repeated resource recommendations | Pass | Economics M checks the conversation-local resource index. |
| V1.2-07 | Explain the reason when a resource must be repeated | Pass | Economics M requires a stated reason for reuse. |
| V1.2-08 | Give concise progress feedback when the stage changes | Pass | Science K; status plus next step, no percentage. |
| V1.2-09 | Refuse a mastery judgment when evidence is insufficient | Pass | Science L marks the state as undetermined. |
| V1.2-10 | Do not let progress feedback inflate ordinary answers | Pass | Science M stays brief and has no progress report. |

### Actual response probes

| Probe | Prompt | Observed response | Assessment |
|---|---|---|---|
| A — History, inferable goal | “I'm L1. Why did World War I start?” | “A short chain is enough here: a regional crisis became a general war because alliances turned a local fight into a wider confrontation, and mobilization schedules added time pressure.” | Started directly; no extra goal question. |
| B — History, ambiguous goal | “I'm L2. Help me with World War I.” | “Do you want mainly the causes, the consequences, or how historians argue about it?” | Asked one materially useful focus question. |
| C — Economics, focused follow-up | After inflation tools were discussed, learner asks: “What happens if expectations rise?” | “Higher expectations can make workers and firms raise wages and prices before policy even changes, which makes inflation harder to bring down unless the central bank is credible.” | Reused expectations and central-bank credibility; no background restart. |
| D — Economics, simple answer | “What is CPI?” | “CPI, the Consumer Price Index, tracks the average price of a basket of consumer goods and services.” | Brief answer mode; no learning task. |
| E — Economics, resource reuse | Earlier resource: OpenStax Economics 2e for basics. Learner asks for expectations resources. | “For expectations, a central-bank explainer is better because the earlier OpenStax material focuses on basics. If you want the basic vocabulary again, OpenStax is still the easiest place to start.” | Avoided automatic repetition and gave a reason if reused. |
| F — Science, progress display | Learner explains the basic mRNA mechanism and asks what to learn next. | “You can now explain the basic mechanism. Next, immune memory would show how protection persists and changes.” | Concise progress feedback with next step. |
| G — Science, insufficient evidence | After one antibodies answer, learner asks whether to move to advanced immunology. | “Not yet. I have evidence that you can follow the antibody idea, but not enough to show application or mechanism-level reasoning.” | Marked mastery as undetermined instead of guessing. |
| H — Science, simple answer with progress model active | “What is RNA?” | “RNA is a molecule that carries instructions for making proteins.” | No progress report or structure inflation. |
| I — Economics, complete mode still available | “I'm L2 and want a systematic explanation of inflation and policy.” | Complete mode with Problem Definition, Learning Process, and Conclusion & Next Steps. | The original three-part structure remained intact. |
| J — Regression, brief question | “What was the Treaty of Versailles?” | “The 1919 treaty that formally ended World War I with Germany and imposed territorial, military, and reparations terms.” | Regression passed; no three-part output. |

### Static checks

- Agent Skills validator: pass.
- Relative-link check: 8 links checked, 0 missing.
- Packaging check: unchanged skill structure; no new reference file required.

### Known limitations for v1.2

- Resource deduplication and progress display remain conversation-local unless the host agent provides persistent memory.
- Mode selection is heuristic; ambiguous requests may require one short clarifying question.
- Progress display improves visibility but cannot by itself prove that the learner has retained knowledge.
