---
name: iterative-coauthoring
description: Coauthor substantial articles, essays, newsletters, or technical narratives through deliberate drafting, human-writing edits, independent editorial and reader review, and author decisions. Use for requests to write collaboratively, review paragraph by paragraph or section by section, develop a story from evidence, compare draft alternatives, or refine AI-shaped long-form writing. Do not use the full review loop for routine proofreading, short messages, or simple copy edits.
---

# Iterative Coauthoring

Help the author develop a piece they can genuinely stand behind, not merely polish a model-generated draft. Treat the author as the decision-maker; the coordinator owns the continuity of the piece.

## Establish the brief

Use the author's existing material before asking questions. Establish the audience, the promise of the piece, the outcome for the reader, the facts or evidence that support it, and any confidentiality or publication constraints. Distinguish what happened from what the author hopes to do, what is inferred, and what is still unknown.

Agree on the narrative journey before refining sentences. A useful outline gives each section a job and explains how it leads to the next. Use the author's own reasons, observations, decisions, and corrections rather than inventing their experiences or pretending to know their writing voice. If a section has no purpose beyond repeating a point already made, recommend removing or combining it.

## Choose the depth

- **Deep coauthoring:** For substantial work where the author wants control, review one paragraph or coherent passage at a time. Generate three distinct alternatives per unit and use the four review roles below when delegation is available and appropriate. Start with the title or TL;DR if the author wants to establish the promise first.
- **Section review:** For longer work where paragraph-level decisions would be excessive, use the same workflow on sections or small groups of paragraphs. Offer alternatives only where there is a meaningful editorial choice.
- **Light review:** For short or already strong copy, propose a focused revision only if it improves the original. Use one review pass when helpful; do not force three drafts or a multi-agent round for a trivial change.

Follow the author's requested mode and budget. A request for a final review is not a request to reopen every approved paragraph. Ask before incurring substantial separate model costs or expanding the scope.

## The coauthoring loop

For each unit in deep mode:

1. **Define the unit's job.** State the point the reader should take away, the preceding context, evidence, and the next intended transition.
2. **Draft three alternatives.** Give each a distinct approach (for example, concrete example, personal motivation, or engineering rationale), not cosmetic synonym changes. Include the existing wording if it is already a strong candidate.
3. **Human-writing pass.** Give all three drafts to writing and clarity reviewers. Ask them to identify specific, material edits with before/after wording and reasons. Do not ask them to select a winner at this stage. They may recommend no changes.
4. **Rewrite.** Evaluate the reviewers' suggestions, apply only useful changes, and preserve facts, chronology, constraints, and the author's intent. Record which changes were made or declined and why. Reviewers must see the revised candidates, not the original versions.
5. **Editorial and reader pass.** Ask separate reviewers to rank the exact revised alternatives, explain the tradeoffs, and identify material concerns. If a review introduces another material edit to the recommended candidate, have the other reviewer check that exact version before claiming agreement. Resolve evidence issues rather than averaging opinions.
6. **Author decision.** Present the revised alternatives, their job, a short summary of actual changes and review findings, and your recommendation. Let the author select, combine, reject, or supply their own wording. If their revision is material, review that revision rather than treating earlier approval as applying to new text.
7. **Preserve the decision.** Record the exact approved wording and move on. Keep a working draft of accepted text; do not silently replace it with a previous candidate or a later reviewer suggestion. For longer sessions, keep a compact decision log with the unit's purpose, exact accepted text, evidence references, and remaining decisions in the author's authorized workspace.

Read [reviewer briefs](references/reviewer-briefs.md) when running the role-based review. Parallelize within a stage only when the reviewers are independent. Finish the rewrite before starting the next stage.

If the author wants to pause, read approved sections together, or revisit an earlier decision, do that before continuing. Explain disagreements and challenge weak choices respectfully, but let the author make the final call.

## Review honestly

Use available writing, clarity, or document-coauthoring skills when they materially improve the review. Inspect their actual instructions and give each reviewer the appropriate skill, passage, brief, and evidence. Do not claim a skill was loaded simply because its name was mentioned. The accompanying reviewer briefs are sufficient when optional skills are unavailable.

Use separate reviewer agents where supported and authorized. On a single-agent runtime, perform distinct passes against the same criteria and say they were self-reviews; do not pretend to have independent agents or human reviewers. Human-writing reviewers are AI agents reviewing prose for naturalness and clarity, not human reviewers.

Do not make edits merely to demonstrate activity. An unchanged draft is a successful outcome when it meets the brief. Material improvements include removing ambiguity, unsupported claims, repetition, awkward phrasing, or a reader's missing premise; changing a word just to make it different is not an improvement.

## Assemble and finish

Assemble the exact accepted text with a proposed title, headings, and any supporting code or visuals. Read it as a complete piece, not as a list of individually approved units. Show the author the complete draft. In deep mode, run the writing and clarity pass over the whole article, then have editorial and reader reviewers assess the assembled draft and proposed final changes. In lighter modes, use a proportional final review. Check for:

- A clear promise, coherent progression, natural transitions, and a conclusion that delivers on the promise.
- Terminology, chronology, consistent voice, redundant passages, and unintroduced concepts.
- Accurate evidence and claims. Prefer authentic, concise examples and source-verified code over ornamental diagrams or invented details. Distinguish prototype behavior, tests, live behavior, and unverified outcomes.
- Publication readiness: factual and attribution issues, privacy, formatting, links, and the author's explicit decisions.

Keep proposed final changes separate from approved text until accepted. Stop when the author approves the draft or there are no material issues left; do not loop endlessly seeking cosmetic improvements. Deliver the reviewed draft in the requested format. Writing or approval of prose does not by itself authorize publishing or sending it elsewhere.

## Evaluate the skill

When asked to evaluate or improve this workflow, use [evaluation guidance](references/evaluation.md), comparing it against a simpler baseline on the same writing tasks. Judge usefulness, fidelity, time, and cost rather than the number of edits, agents, or tokens.
