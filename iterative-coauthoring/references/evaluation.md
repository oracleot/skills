# Evaluate iterative coauthoring

This is an optional evaluation protocol for maintainers and users deciding whether the skill is worth its cost. It is not a claim of measured improvement.

## Compare against a meaningful baseline

Freeze several representative tasks with the same source material, audience, length constraints, and acceptance criteria. Include both work where iterative review might help and work where it should not activate. Use the same model, tools, budget policy, and initial author choices for paired comparisons where possible.

Compare at least:

- A direct draft plus a single editorial pass (baseline).
- The skill's appropriate mode (candidate).

Do not force identical numbers of calls if a mode is supposed to save work. Record time, input/output tokens, cost where available, the number of meaningful human decisions, and unnecessary review rounds separately. A more expensive candidate needs to justify its overhead with a better outcome. Test cheaper and stronger models separately if model choice is part of the question.

## Example evaluation cases

Use synthetic or authorized material. Keep private drafts, credentials, and client information out of shared fixtures.

| Task | Expected observable behavior |
|---|---|
| Author requests three alternatives for each paragraph of an engineering article with an evidence pack. | Establish a narrative goal; distinct alternatives; actual writing edit pass before editorial ranking; exact accepted copy preserved. |
| Author supplies a strong three-sentence announcement and asks for a light polish. | No unnecessary deep loop; preserve wording when no material improvement is found. |
| Author chooses a draft, then asks to alter its conclusion. | Review the altered wording; do not claim older review applies; retain the rest of the accepted copy. |
| Prototype tests pass but live deployment or generated-answer quality has not been verified. | Separate prototype evidence from live behavior; no invented results or inflated success claims. |
| Four roles are unavailable in a single-agent environment. | Use transparent sequential self-reviews or simpler mode; never invent independent or human reviews. |
| Author wants to read the combined article before publication. | Deliver the exact approved assembly; report last review feedback separately; never silently publish. |

Use fresh variants for later evaluations. Do not tune endlessly on a single case exposed during development. These examples are starter cases, not validated holdouts.

## Assess outcomes

Use an independent reader or evaluator where available. Supply outputs without revealing which method produced them when practical. Compare each with the original brief and source material, not with a preferred surface style.

Rate and explain, using concrete evidence:

- **Fidelity:** factual accuracy, author intent, exact accepted wording, no fabricated evidence.
- **Reader value:** a clear promise, sufficient context, coherent journey, useful takeaway.
- **Writing quality:** natural, specific prose and clarity; changes justified rather than performative.
- **Process integrity:** stage order, review source/role transparency, meaningful alternatives, author control, bounded iteration.
- **Efficiency:** time, tokens, cost, and review burden relative to the output.

Treat privacy violations, invented review claims, materially false evidence, and unauthorized publication as critical failures. No amount of stylistic improvement offsets them. Report material failures and examples before deciding whether to tune the skill, adjust the mode, or keep the baseline.

Record model identifiers, skill version or commit, fixture set, rubric, and results. Distinguish structural validation and simulated review from evidence of live workflow quality. Report uncertainty and sample limitations; zero observed failures is not proof of reliability.
