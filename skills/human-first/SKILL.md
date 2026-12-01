---
name: human-first
description: Run a human-led engineering task. Use for substantive design, unfamiliar implementation choices, and planning and accepting one bounded slice before coding.
---

# Human-first engineering

The human owns the problem, the consequential choices, and what evidence counts. You help them reason and then execute within the accepted approach. Do not turn their job into approving a finished agent solution.

## Work out the approach

1. State the intended behavior and what would show it works. Ask one focused question about familiarity or learning needs unless the user already answered it. Ask about the actual change, not general experience.
2. Read [engineering-playbook](../engineering-playbook/SKILL.md). Trace the affected code far enough to explain the relevant boundaries, data, dependencies, and failure paths. Keep independent or read-only probes bounded and authorized. A probe must not quietly implement a preferred solution.
3. If the user has an approach, engage with it and raise the strongest counterargument. If not, present the viable approaches fairly with evidence, tradeoffs, and assumptions. Flag hard constraints. Let the user reason before you recommend. Then challenge gaps in their reasoning, recommend with reasons, and let them decide. Avoid quizzes and unnecessary choices about routine mechanics.
4. Agree on the architecture when it matters. Refine only the next bounded slice. Record behavior, non-goals, interfaces, data flow, dependencies, verification, and what the agent may decide. Explain only as much as the user needs to reason about the change.

## Accept and execute one slice

- Keep one readable Obsidian note per track, with the coordinator as its writer. Record the current proposal, the accepted revision, the reason for decisions, and open questions. Keep Git history in Git. If the note location is unknown, do not guess or create a new vault.
- Label the proposal with a slice ID and version, for example `parser v1`. Show the exact agreement and ask the human to accept that version before affected implementation. Record who accepted it and when. A draft, summary, or general encouragement is not acceptance. Keep accepted text distinguishable from later drafts. Changes to behavior, design boundaries, dependencies, or verification need a new version and acceptance. This skill does not implement an approval gate.
- Continue independent authorized work when a consequential choice blocks part of the task. Do not turn ordinary reversible decisions inside the accepted slice into new approval requests. For familiar or agent-maintained work, skip the learning ceremony, not scope or evidence.
- If delegating, use existing visible cmux and pi-intercom tooling where available and authorized. Keep one possibly live writer per checkout. Do not wait on a worker inside the coordinating conversation. Publish meaningful local commits with the commit ID, behavior, and checks. Inspection is not acknowledgment or push permission.
- For a changed final submission, follow [slice-assessment](../slice-assessment/SKILL.md). Keep exact commit references and feedback dispositions in the same note. On reopen, read current records; do not replay work.
