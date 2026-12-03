---
name: design-record
description: Creates and keeps up to date a single-page HTML "design record" for a design project. The record lays out the problem, aims, how the product works today (read from the code), data, ideas, plan, decisions, questions for the team and risks, with every claim linked to its source. Use when a designer starts a new project, feature or redesign, or comes back to one. Also use whenever design work on a project produces something worth keeping: a finding from the code or data, an answer from the team, a decision, a new idea, a question to ask, or a change of plan. Use when the user says "design record", "project page", "update the record", "add this to the record" or "what do we know so far".
---

# Design record

A design record is one HTML page per project. It is the designer's working memory and the page they walk stakeholders through. It says what the problem is, what we know and how we know it, what we've decided, and what we still need to find out.

The record must stay **true**, **sourced** and **current**. A record that is out of date or full of unsourced claims is worse than none, because people trust it.

## Golden rules

1. **Every claim has a source, or is marked as a guess.** Sources are code (file path), a person (their exact words, where and when), data (file and how it was worked out), a document, or a screenshot. If you can't point to one, put the claim under "Our guesses, still to check" or give it a `Guess` source chip. Never present a guess as fact. See "What needs a source" below.
2. **Quote people exactly.** Copy their words; don't tidy them. If you're summarising, say so ("In short, Dana said…").
3. **Plain English.** Short sentences, no jargon, no unexplained acronyms. Write for a stakeholder who has five minutes. Use British spelling unless the designer writes otherwise.
4. **No personal or secret data, ever.** No names, emails, IDs or results of members of the public or individual staff in data. Use totals and percentages. No passwords, API keys, tokens, connection strings or internal URLs that carry tokens. Names of the team members you worked with are fine.
5. **Keep it out of the product's code.** The record lives outside the repo (see "Where it lives"). Never commit it, never push, and never add it to a product branch.
6. **Never rewrite history.** Answered questions keep their original wording. Changed decisions get crossed out and stay. Every update adds a line to "Updates".
7. **Small, targeted edits.** Edit the section that changed. Don't regenerate the whole page; that loses wording people have already read and agreed.

## What needs a source

- **Needs a chip:** every fact, number, quote, rule, state, limit, answer and decision.
- **Doesn't need one:** journey steps and flows (they summarise sourced facts nearby), items under "Our guesses" (they are guesses by definition), ideas, plan steps and open questions. A question may carry a chip saying where it came from.
- **The designer is a source.** What they tell you in the chat is a `Person` chip: "<Name>, in this chat, <date>", with their words.
- **Looking and finding nothing is a finding.** "No analytics in the code" is sourced with a `Code` chip that says what you searched and where ("Searched src/ for analytics, tracking and gtag: no matches").
- **Documents with no author or date:** say so on the card ("No author or date on the file; received from <who> on <date>").
- **One chip per citation.** If the same file backs two claims, give each its own chip and id.

## Where it lives

Default home: `~/Documents/Design Records/`. Each project gets a folder:

```
~/Documents/Design Records/
  records.md                 ← index: one line per project
  <Project Name>/
    index.html               ← the record
    img/                     ← screenshots, mock-ups and sketches it uses
```

`records.md` lets you find the record again in a later session. One line per project:

```
- <Project Name> · record: ~/Documents/Design Records/<Project Name>/index.html · repos: <path(s) to the product's code> · started YYYY-MM-DD
```

If the designer asks for another location, use it and record the path in `records.md` anyway. If the record has to sit inside a git repo, add its folder to that repo's `.git/info/exclude` (local only, never `.gitignore`) so it can't be committed by accident, and tell the designer you did.

## Finding the record

At the start of any design task:

1. Read `~/Documents/Design Records/records.md` if it exists.
2. Match the project by name, or by the current folder against each line's `repos:` paths.
3. If you find it, read the record's "Where things stand", "Questions" and "Updates" sections before doing anything else. They're the fastest way to get back up to speed.
4. If there's no record and this is real project work (not a one-off question), offer to start one: "Want me to start a design record for this? It'll keep the problem, findings, decisions and questions in one page as we go." Don't create one without a yes.

## Starting a new record

1. **Ask only what you can't find out.** At most these, in one message, skipping any you already know:
   - What's the project called, and what product is it part of?
   - What were you asked to do, by whom? (paste the brief or the message if there is one)
   - Where's the code? (a path to the repo on this computer, if they have it)
   - What else do you have? (meeting notes, Slack threads, data files, screenshots)
2. **Copy the template.** Create the folder, copy `template/index.html` from this skill folder to `<Project Name>/index.html`, and create `img/`. Add the line to `records.md` (create it with a `# Design records` heading if it's missing).
3. **Gather before you write.** Read the brief and notes. If there's a code path, read the code for the area in question: screens, states, validation rules, data fields, copy, feature flags. **Read only. Don't change any code, and don't switch branches without asking.** If there's data, work out totals only.
4. **Fill in the sections** using `reference/sections.md`. Fill the optional ones you have real content for, and **delete the rest**; an empty or placeholder section is worse than none. Core sections always stay: if one has nothing yet (often Decisions), replace its contents with one `<p class="empty">` line saying why and what will go there. Repeat any part as often as you need (several flows, several tables, more groups). The side nav and the background shades sort themselves out from what's left.
5. **Set the accent colour.** Look for the product's brand colour in the code: design tokens, a theme or Tailwind config, or the primary colour of the design system it's built on (check its package in `package.json`). Set `--accent`, `--accent-soft` (a very light tint) and `--accent-deep` (a darker shade, for text; it must be readable on white). If you can't find one, leave the default blue.
6. **Run the checks** in "Before you finish" below.
7. **Open it for the designer** (for example `open "<path>/index.html"`; if that's blocked, give them the path). Tell them in two or three lines what's in it and what's still open.

## Keeping it up to date

The record is only useful if it changes as the project does. **Update it as part of the work, without being asked**, whenever any of these happens in the conversation:

| What happened | Where it goes |
|---|---|
| A finding from the code (a state, rule, limit or field) | How it works today, with a `Code` source |
| A number from data | What the data shows (totals only), with a `Data` source |
| Someone answers a question | Questions: change its status, add the answer, "What this means for us" and the source. Then check whether it changes anything else on the page |
| A new question comes up | Questions, as `is-open` (Not asked yet) or `is-waiting` once asked |
| A decision is made | Decisions, newest first. If it replaces one, add `superseded` to the old one and say so in the new one |
| A new idea, or one set aside | Ideas (`is-aside` and why, for set-aside ones) |
| The plan or the next step changes | The plan, and Where things stand |
| A new risk or limit | Risks and limits |
| A guess is confirmed or disproved | Move it out of "Our guesses" into the right section with its source, or strike it and say what we found |

Every update also:
- bumps `<meta name="record-updated" content="YYYY-MM-DD">` (get today's date from the system, don't guess);
- adds one line at the top of "Updates" (date + what changed, in plain words);
- keeps "Where things stand" true (next step, waiting on, phase);
- adds any new source to the "Sources" table;
- ends with one line to the designer: `Updated the design record: <what changed>.`

**Don't update for:** small talk, things you're unsure of (ask first), or work that went nowhere. If the designer says not to update, don't.

**When an update would contradict the page** (a new answer shows an earlier finding was wrong), fix the earlier text, say what changed in "Updates", and tell the designer. Don't leave both versions standing.

## Adding a section of your own

The template is the base that fits every project. Many projects need something of their own: a before/after comparison of screens, a set of personas, a content audit, a timeline, a prototype gallery, an interactive demo of a rule. Add it when it helps people understand or decide:

- Put it in the order that tells the story (usually after "How it works today" or "Ideas").
- Give it `<section id="…" class="band" data-nav="Short name">` so the nav picks it up. The background shades alternate by themselves; use `band band-dark` only for a section that should stand out.
- Build it from the existing parts in `reference/components.md` (cards, grids, tables, source chips) before inventing new styles. Add any new CSS to the `<style>` block with a comment naming the section.
- It follows the same rules: sourced, plain, no personal data.

## Before you finish (every create and every update)

- [ ] No placeholders left: search the file for `{{`. That includes every date (`record-updated`, decision and update dates) and the footer.
- [ ] Every fact, number and quote has a source chip, or is clearly marked as a guess.
- [ ] Every source chip's `aria-describedby` matches a unique `id` on its card. Use a prefix per section (`src-p1`, `src-c3`, …) and never reuse one. A quick check: count `id="src-` and compare with the number of unique ids.
- [ ] No personal data, secrets or tokens.
- [ ] `record-updated` is today, and "Updates" has a line for this change.
- [ ] "Where things stand" is still true.
- [ ] The HTML is valid: tags closed, no stray text outside elements. If you can, open it and check it looks right.

## Sharing it

- **Walking someone through it:** open `index.html` in a browser. Hovering over or tapping a source chip shows its evidence.
- **As a PDF:** File → Print → Save as PDF. The print layout writes every source out under its chip.
- **Sending the file:** zip the project folder (the page needs its `img/` folder). Remind the designer the record may hold internal information, so share it only where the project's own documents can go.

## Reference files (in this skill folder)

- `template/index.html`: the base page. Copy it; never edit the template itself.
- `reference/sections.md`: what goes in each section, with examples of good and bad wording.
- `reference/components.md`: copy-paste HTML for every part (source chips, questions, decisions, ideas, facts, tables).
