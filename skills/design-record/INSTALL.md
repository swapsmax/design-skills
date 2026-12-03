# Install the design-record skill

You don't need to type any commands yourself. Copy a prompt below (use the copy button at the top right of each box), paste it into Claude Code, and Claude does the rest.

Works in the Code tab of the Claude desktop app, or with `claude` in Terminal.

## 1. Install

```text
Install the design-record skill for me as a personal Claude Code skill.
1. Download https://github.com/swapsmax/design-skills/archive/refs/heads/main.tar.gz into a new temporary folder and unpack it there.
2. Copy the skills/design-record folder from it to ~/.claude/skills/design-record, so that the file ~/.claude/skills/design-record/SKILL.md exists. If ~/.claude/skills/design-record already exists, ask me before replacing it.
3. Don't change any of the files.
4. Delete the temporary folder.
5. Show me the files in ~/.claude/skills/design-record.
```

Claude may ask your permission to download and copy files. Say yes.

## 2. Start a new session

Skills load when a session starts, so open a **new** session (or quit and restart `claude`). Then check it worked:

```text
Do you have a skill called design-record? Tell me in one sentence what it does.
```

## 3. Optional: make Claude use it every time

Out of the box, Claude uses the skill when your work sounds like project work. To make it remember every time, paste this once:

```text
Add the section below to my personal ~/.claude/CLAUDE.md. Create the file if it doesn't exist, and don't change anything else in it.

## Design records
When I'm doing design work on a project, use the design-record skill: find the project's design record (or offer to start one) and keep it up to date as we learn things. Tell me in one line what you changed.
```

## 4. Try it

```text
I'm starting work on [project]. [Paste the brief or the message.] The code is at [path]. Start a design record.
```

More prompts are in the [README](README.md#using-it).

## Updating to the latest version

```text
Update my design-record skill. Download https://github.com/swapsmax/design-skills/archive/refs/heads/main.tar.gz into a new temporary folder, unpack it, and replace ~/.claude/skills/design-record with its skills/design-record folder. Don't touch anything in ~/Documents/Design Records. Delete the temporary folder, then tell me which files changed.
```

Your design records are never changed by an update. Start a new session afterwards.

## Removing it

```text
Remove my design-record skill: delete the folder ~/.claude/skills/design-record. Don't delete ~/Documents/Design Records, and remove the "Design records" section from ~/.claude/CLAUDE.md if it's there.
```

## If something goes wrong

- **Claude says it can't download from GitHub** (for example on a locked-down network): on the [repo page](https://github.com/swapsmax/design-skills), click **Code → Download ZIP**. Then paste:

  ```text
  Install the design-record skill from ~/Downloads/design-skills-main.zip as a personal Claude Code skill. Unzip it into a new temporary folder, copy its skills/design-record folder to ~/.claude/skills/design-record so that ~/.claude/skills/design-record/SKILL.md exists, don't change any files, delete the temporary folder, and show me the files.
  ```

- **Claude doesn't know the skill:** make sure you started a new session, then ask Claude to show you `~/.claude/skills/design-record/SKILL.md`. If the file is one folder deeper (for example `design-record/design-record/SKILL.md`), ask Claude to move it up one level.
- **Anything else:** [open an issue](https://github.com/swapsmax/design-skills/issues).
