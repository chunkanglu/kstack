---
name: engineering-playbook
description: Choose evidence and implementation steps for an accepted feature, bug fix, or refactor using selected pstack engineering principles.
disable-model-invocation: true
---

# Engineering playbook

Use this from [human-first](../human-first/SKILL.md) or for an explicit engineering review of an approach. This skill does not grant implementation authority.

Pick one main playbook. Use [the pinned upstream snapshot](../../reference/upstream/README.md) for reasoning, not permission or tool instructions. Do not follow upstream Cursor subagent, model, loop, or PR steps.

| Task | Steps | Upstream reference |
|---|---|---|
| Feature | Trace a caller to its effects. Name the smallest behavioral change, data owner, contract, and check. Implement within the accepted slice. | [Feature](../../reference/upstream/pstack/skills/poteto-mode/playbooks/feature.md) |
| Bug fix | Reproduce the observed failure on the relevant surface. Test hypotheses, fix the first wrong state or action, and rerun the original check. If reproduction is unavailable, report why and limit the claim. | [Bug fix](../../reference/upstream/pstack/skills/poteto-mode/playbooks/bug-fix.md) |
| Refactor | Record the behavior that must not change. Compare before and after on the same check. Prefer deleting a branch, state, or layer over adding a wrapper. Separate any contract change. | [Refactoring](../../reference/upstream/pstack/skills/poteto-mode/playbooks/refactoring.md) |

When crossing a real module or ownership boundary, use [Architect](../../reference/upstream/pstack/skills/architect/SKILL.md) to compare data shapes and responsibilities. Apply [Foundational Thinking](../../reference/upstream/pstack/skills/principle-foundational-thinking/SKILL.md), [Laziness Protocol](../../reference/upstream/pstack/skills/principle-laziness-protocol/SKILL.md), and other principles only where they change a choice. Keep bulk output out of the main conversation.

[Prove It Works](../../reference/upstream/pstack/skills/principle-prove-it-works/SKILL.md): verify observable behavior on the real artifact where practical. Give the exact check, result, and limits. Compilation alone is not proof of behavior. Explain the baseline and method before claiming a measured improvement.
