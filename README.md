# kstack

A human-first, skills-first port of [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/dd24b6707267cd89c6621c4efc6fa91a1d0666ec/pstack). Keep its emphasis on small changes, clear data ownership, and direct evidence. The human owns consequential choices and accepts one bounded slice before implementation.

| Skill | Purpose |
|---|---|
| [human-first](skills/human-first/SKILL.md) | Discuss the approach, record and accept the next slice, and coordinate within its scope. |
| [engineering-playbook](skills/engineering-playbook/SKILL.md) | Pick feature, bug-fix, or refactor guidance and gather evidence for the real change. |
| [slice-assessment](skills/slice-assessment/SKILL.md) | Get separate correctness and simplification assessments of one submitted commit. |

The [upstream snapshot](reference/upstream/README.md) includes all 24 principles and selected playbooks, skill text, and guides. Pi discovers only the three local skills. The upstream snapshot retains Lauren Tan's [MIT notice](reference/upstream/pstack/LICENSE). It does not run or grant permission.

When authorized to try the package, run `pi -e /absolute/path/to/pi-human-pstack` and start with `/skill:human-first`. This loads the package for one invocation. The package has no runtime dependencies and does not require another Pi package.

**Current limit:** These skills guide the coordinator; they do not enforce note persistence, acceptance, dispatch, or recovery. Use existing visible worker tools only where available and authorized. An unavailable independent assessment stays missing. The next test is one real accepted slice through both assessments, correction, and note reopen. The workflow has not been tested live.
