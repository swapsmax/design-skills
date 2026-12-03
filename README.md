# Design skills

[Claude Code](https://claude.com/claude-code) skills for designers. You install a skill by pasting a prompt into Claude Code; Claude does the rest.

## Install the design-record skill

Copy this (use the copy button at the top right of the box), paste it into Claude Code, and press Enter:

```text
Install the design-record skill for me as a personal Claude Code skill.
1. Download https://github.com/swapsmax/design-skills/archive/refs/heads/main.tar.gz into a new temporary folder and unpack it there.
2. Copy the skills/design-record folder from it to ~/.claude/skills/design-record, so that the file ~/.claude/skills/design-record/SKILL.md exists. If ~/.claude/skills/design-record already exists, ask me before replacing it.
3. Don't change any of the files.
4. Delete the temporary folder.
5. Show me the files in ~/.claude/skills/design-record.
```

Then start a **new** session, because skills load when a session starts. To check it worked, ask: "Do you have a skill called design-record?"

Updating, removing, making Claude use it every time, and fixing problems: see [INSTALL.md](skills/design-record/INSTALL.md).

## Skills

| Skill | What it does | Install |
|---|---|---|
| [design-record](skills/design-record/) | Starts one HTML page per project and keeps it updated as you work: the problem, the aims, how the product works today (read from the code), decisions, questions for the team, and risks. Every claim links to its source. | [Prompts](skills/design-record/INSTALL.md) |

## Suggestions

Open an issue if a skill gets something wrong or you'd like a new one.

## Licence

Use only. You can install the skills and use them in your work, and anything you make with them is yours. You can't modify, redistribute or republish the skills themselves. See [LICENSE](LICENSE).
