# Design record: a Claude Code skill

This skill gets Claude Code to keep one HTML page per project. The page sets out the problem, aims, how the product works today (read from the code), data, ideas, plan, decisions, questions for the team, and risks. Every claim links to where it came from. Claude starts the page when you begin a project and updates it as you work.

## Install (about 2 minutes)

Open Claude Code (the Code tab in the Claude desktop app, or `claude` in Terminal), then copy this, paste it in and press Enter:

```text
Install the design-record skill for me as a personal Claude Code skill.
1. Download https://github.com/swapsmax/design-skills/archive/refs/heads/main.tar.gz into a new temporary folder and unpack it there.
2. Copy the skills/design-record folder from it to ~/.claude/skills/design-record, so that the file ~/.claude/skills/design-record/SKILL.md exists. If ~/.claude/skills/design-record already exists, ask me before replacing it.
3. Don't change any of the files.
4. Delete the temporary folder.
5. Show me the files in ~/.claude/skills/design-record.
```

Then start a **new** session, because skills load when a session starts.

[INSTALL.md](INSTALL.md) has prompts to check it worked, make Claude use it every time, update it, remove it, and fix problems.

## Using it

Start a project:

> I'm starting work on [project]. [Paste the brief or the Slack message.] The code is at [path]. Start a design record.

Claude asks for anything it's missing. Then it reads the code (read only) and creates `~/Documents/Design Records/[Project]/index.html`. Open that file in your browser.

As you work, Claude updates the page by itself when you find something out, get an answer, make a decision or change the plan. You can also say:

- "Add this to the record: [paste the answer or the note]"
- "Dana answered question 3: [paste]. Update the record."
- "What's still open?" (Claude reads it from the record)
- "We've decided to go with idea 2 because [reason]."
- "Add a section comparing the current screens with the new ones." (projects can have sections of their own)

## Good to know

- **It's not a background process.** Claude updates the page while you're working with it in a session. If you learn something away from Claude, paste it in next time.
- **It stays out of the code.** The page lives in `~/Documents/Design Records/`, not in the product repo, and Claude never commits or pushes it.
- **Sources or it's a guess.** Anything without a source is shown as "Our guess". Hover over or tap a source chip to see the evidence.
- **No personal data.** Data is shown as totals only, and there are never any passwords or keys. Still, check before you share it: the page holds internal project information.
- **Sharing:** open the page and walk people through it, or use File → Print → Save as PDF. To send the file itself, zip the project's folder, because the page needs its `img/` folder.
- **Cost:** reading a big codebase uses tokens. Sonnet on high effort is plenty.

## What's in the skill

- `SKILL.md`: the instructions Claude follows.
- `template/index.html`: the base page.
- `reference/sections.md`: what goes in each section.
- `reference/components.md`: the HTML for each part.

Questions or ideas: open an issue on this repo.
