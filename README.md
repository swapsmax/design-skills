# Design skills

[Claude Code](https://claude.com/claude-code) skills for designers. Each skill is a folder in `skills/` that you copy into `~/.claude/skills/`. Claude then uses it when what you're doing matches.

## Skills

| Skill | What it does |
|---|---|
| [design-record](skills/design-record/) | Starts one HTML page per project and keeps it updated as you work: the problem, the aims, how the product works today (read from the code), decisions, questions for the team, and risks. Every claim links to its source. |

## Installing a skill

Open Claude Code and paste this, swapping in the skill's name:

> Install the `design-record` skill from https://github.com/swapsmax/design-skills as a personal skill. Download the repo into a temporary folder, then copy its skills/design-record folder so the files end up at ~/.claude/skills/design-record/SKILL.md. Don't change any of the files. Then delete the temporary folder and show me the contents of ~/.claude/skills/design-record.

Then start a **new** session, because skills load when a session starts. Each skill's own README has prompts to try.

To update a skill later, paste the same prompt and add "replace the old copy".

## Suggestions

Open an issue if a skill gets something wrong or you'd like a new one.

## Licence

Use only. You can install the skills and use them in your work, and anything you make with them is yours. You can't modify, redistribute or republish the skills themselves. See [LICENSE](LICENSE).
