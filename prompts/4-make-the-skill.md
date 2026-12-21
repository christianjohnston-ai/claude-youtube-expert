Read every file in research/. Condense all of it into one Claude Code skill so that any future agent becomes an expert in [YOUR NICHE].

Create ~/.claude/skills/[niche]-expert/SKILL.md (personal skills work in every project) starting with this header:
---
name: [niche]-expert
description: [one or two sentences: what this skill knows and exactly when an agent should use it]
---

In SKILL.md:
1. Core principles: what the experts agree on, in plain words.
2. Playbooks: step-by-step processes an agent can follow for the most common tasks in [YOUR NICHE].
3. Rules and checklists: the numbers, thresholds and do/don't lists.
4. Mistakes to avoid.
5. Where the experts disagree, and when each approach fits.

Keep SKILL.md under 500 lines. Put long detail (full frameworks, examples, each expert's notes) in reference files in the same folder and link them from SKILL.md.

When you are done, show me the skill's description and the list of files you created.
