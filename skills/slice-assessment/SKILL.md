---
name: slice-assessment
description: Coordinate or perform separate read-only correctness and simplification assessments of a submitted local commit.
disable-model-invocation: true
---

# Slice assessment

Assess the exact changed final submission against the accepted slice. A provisional checkpoint is inspectable but is not an assessed final. This skill does not launch workers automatically.

## Coordinator

1. Identify the accepted revision, base commit, submitted commit, and declared checks. Check that the submission matches its scope. Give both roles the same contract and exact commits. Do not send either role the other's assessment before its initial judgment.
2. Use separate visible, read-only reviewer and refactorer sessions when tooling and authority permit. If either role cannot run independently, report it as missing. Sequential self-checks are useful, but not independent coverage.
3. Judge both reports against the scope and evidence. Preserve the relevant feedback, exact commit and location, and reasons for acting or not acting. Reconcile old feedback explicitly when the code changes.
4. Arrange in-scope fixes without a new human approval, after confirming the prior writer has stopped before another takes over. Ask the human about consequential departures from the agreement. A changed correction gets both assessments again. Do not automatically push, merge, reopen a worker, or replay an uncertain action.

## Reviewer or refactorer

Stay read-only. Check the assigned commit, not a moving branch. Report findings; the coordinator owns fixes.

- **Reviewer:** Check intended behavior, failure paths, and whether verification supports the claims. Use the evidence discipline from [Interrogate](../../reference/upstream/pstack/skills/interrogate/SKILL.md). Name a runnable check when practical. Do not claim a bug was reproduced when you only read code.
- **Refactorer:** Check reader load, ownership, and avoidable state. Name what can be removed or made simpler and which contract must stay unchanged. Do not propose a redesign by default.

For each material finding, give the exact commit and location, the affected behavior or structure, and the evidence. Distinguish what you ran, what you inferred from source, and what remains unknown. No findings is a valid result. Neither assessment grants human acceptance.
