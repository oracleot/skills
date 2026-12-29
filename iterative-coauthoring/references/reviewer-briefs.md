# Reviewer briefs

Use these briefs as role prompts, not as a requirement to install additional tools. A coordinator adapts them to the project and supplies only relevant author-provided or verified material. Keep private source material inside the authorized workspace.

## Shared input

Supply the exact unit or assembled draft, its purpose, audience, preceding approved text, relevant outline, constraints, and source facts. State whether the review is of original drafts, revised drafts, or a final whole article.

For sequential paragraph work, provide only the context needed to judge the passage and its transition. For final review, provide the full draft. Do not ask a reviewer to assess an article they have not actually read.

## Recommended reviewer resources

The following upstream skills and guides complement the coauthoring loop. They are credited references, not bundled dependencies. Select what materially helps the task; use the embedded reviewer prompts if the resources are not available.

| Resource | Review role | Apply to |
|---|---|---|
| [Humanizer (blader/humanizer)](https://github.com/blader/humanizer/blob/main/SKILL.md) | Writing | Identify formulaic phrasing, unnatural rhythm, and inflated language while protecting meaning and useful author-specific details. |
| [Clarity (Addy Osmani)](https://github.com/addyosmani/clarity/blob/main/SKILL.md) | Writing and clarity | Check substance, author perspective, evidence and reader usefulness; preserve good prose rather than editing merely to remove a pattern. |
| [Google Technical Writing One: Clear sentences](https://developers.google.com/tech-writing/one/clear-sentences) and [Words](https://developers.google.com/tech-writing/one/words) | Clarity and editorial | Precision, concrete vocabulary, consistent terminology, clear references and sentence-level comprehension. These are published guides, not installable agent skills. |
| [Cloudflare Prose](https://github.com/cloudflare/computer/blob/main/.agents/skills/prose/SKILL.md) | Editorial | Readability, specificity, structure and proportion for a technical audience. Apply its general prose guidance; repository-specific rules do not automatically apply to other projects. |
| [Anthropic Doc Coauthoring](https://github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md) | Coordinator and reader | Establish the brief, refine the document progressively, and use its reader-testing stage to identify missing context and confusing transitions. |

Load the selected instructions from the installed skill or official source before the relevant review. Tell reviewers to apply only the guidance pertinent to the task and report the resource name and version/commit when available. Do not install or run third-party tooling automatically. If an optional resource conflicts with the author's brief or the review role, preserve the agreed facts, scope and workflow; do not let a rewriting skill bypass the author decision or edit files directly. When access is unavailable, disclose the fallback and use the briefs below.

## Stage 1: writing and clarity reviewers

### Writing reviewer

> Read the exact draft alternatives and the adjacent approved passage. Review for natural, specific prose, rhythm, unnecessary scaffolding, repetitive constructions, exaggerated emphasis, generic claims, and authentic author perspective. Preserve good deliberate phrasing, meaningful repetition, and the author's facts. Do not invent author experiences or rewrite solely to sound human. Return only material before/after edits for each alternative, with the reason. Say explicitly when no edit is needed. Do not rank the drafts.

### Clarity reviewer

> Read the same alternatives independently. Review for clear subjects and verbs, unexplained terminology, ambiguous references, factual precision, implied chronology, missing context, and needless words. Check material claims against supplied evidence when available. Separate factual corrections from stylistic suggestions. Return exact before/after edits, reasons, and any unresolved facts. Do not rank the drafts or fabricate evidence.

Suggested output:

| Candidate | Original wording | Proposed wording | Reason |
|---|---|---|---|
| A | Exact phrase | Exact replacement | Specific reader benefit |
| B | No change | — | Already clear and faithful |

The coordinator applies useful edits and supplies the resulting candidates to stage 2. Preserve the purpose of each alternative; do not merge all three into the same voice.

## Stage 2: editorial and reader reviewers

### Editorial reviewer

> Evaluate the exact revised alternatives against the unit's declared purpose, the approved surrounding text, the article's narrative, and the author's constraints. Rank them and explain what makes the preferred one work. Identify any remaining evidence, voice, or structural problem. Recommend an exact further edit only if material; otherwise approve the strongest option as written.

### Reader reviewer

> Read the exact revised alternatives as an intended reader who has the surrounding context only. What would you understand? What question would remain unanswered? Does each option lead naturally from the previous passage to the next? Rank them with concrete tradeoffs and explain any confusion; distinguish your inference from what the draft actually says. Recommend an exact further edit only if it materially helps. Do not invent a problem to justify the review.

Suggested output:

- Ranking: B > A > C.
- Preferred version: B, because [specific benefit for reader or piece].
- Remaining material issue: [exact issue and wording, or none].
- Evidence or chronology concern: [specific uncertainty, or none].

Keep each review independent: do not supply the other reviewer's ranking, the coordinator's preferred candidate, or a leading request to agree. If reviewers disagree, compare the reasons against the brief and show the tradeoff rather than treating their votes as a quality score.

## Final assembled review

Give all reviewers the exact full draft. The writing and clarity reviewers focus on cross-paragraph repetition, precision, and rhythm. After any proposed rewrite, editorial and reader reviewers assess the assembled journey, including title, summary, section transitions, payoff, evidence and ending. They should distinguish publication blockers, useful optional refinements, and preferences.

Where approved prose changes materially, present the proposed changes for author approval. If a second review would only repeat earlier conclusions, stop. Do not claim that an actual human reviewed the article when a reviewer was an agent.
