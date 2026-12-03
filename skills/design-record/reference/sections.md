# What goes in each section

The order below is the order on the page. **Core** sections stay in every record; if one has nothing in it yet, show a single empty-state line instead (see `components.md`). **Optional** sections are kept only when there's real content for them; delete them otherwise. Any part can be repeated: two flows, three tables, as many groups as you need.

Headings are short, plain statements that end with a full stop ("Members check, then leave."), not labels ("Problem statement"). Keep the section's `data-nav` label plain ("The problem") so the side nav reads like a contents page.

---

## Hero (core)

- **Headline:** the problem or goal in a few words, in the users' terms. Good: "Worth a second look." / "Forms that don't send people back." Bad: "Project Phoenix: UX Redesign Initiative".
- **Lead:** one or two sentences on what the project is, for whom, and what should change.
- **Meta line:** what kind of record, when it was last updated and after what ("…updated 6 November, after Dana's answers and a read of the code").
- **Drawing:** optional. A simple flat SVG about the subject, in the accent colour. Delete the `<figure>` if there isn't a good one; don't keep the placeholder drawing.

## Where things stand (core)

The section someone reads if they read nothing else. It must be true after every update.

- **Lead:** one sentence on the current state ("We have four ideas and are waiting on the vendor before choosing one.").
- **Phases:** rename them to fit the project's real stages. Mark finished ones `done` and the current one `now`.
- **Next step:** a specific action and who's doing it ("Sam to mock up idea 2 by Friday").
- **Waiting on:** a name and what for, or "Nothing right now".
- The decision and question counts fill themselves in.

## The problem (core)

- **Heading:** the problem in one line, from the user's side.
- **Lead:** what happens today, and why that's a problem.
- **Facts:** two to four bold one-liners, each explained in a sentence or two, each with a source.
- **Journey (optional):** today's steps as the user lives them, three to six steps. Mark the painful step with `pain`.

## What we're aiming for (core)

- **What was asked for:** the brief's goals, in the asker's terms, with a source. Include constraints ("No new pages unless they're needed").
- **We'll know it worked when:** a sign of success that can be checked. If none has been agreed, say "Not agreed yet" and add a question about it.
- **Our guesses, still to check:** the designer's (and your) assumptions, each with why and how to check. This is where unsourced thinking belongs.
- **Not part of this:** what's out of scope, so nobody is surprised.

## Who it's for (optional)

Groups of users, never named individuals: who they are, roughly how many, what they're trying to do, what gets in the way. Each with a source (research, data, a support log, a person who knows them). If you don't know, say what we'd need to find out and add a question.

## How it works today (optional, but usually the most valuable)

What the product really does, read from the code. This is what makes the record trustworthy: it shows designers and stakeholders the truth, not what the spec says.

Good things to put here:
- **The flow:** the steps or screens in order, with the state or route behind each.
- **Every state:** a table of every state a screen can be in (empty, loading, error, partial, full, no permission, expired, …), when it happens and what the user sees. Use the exact copy from the code.
- **Rules and limits:** validation rules, field lengths, required fields, who can see or do what, time limits, feature flags, things that are hard-coded.
- **What data exists:** the fields the screen can use, which tells you what the design can show without new engineering work.
- **Surprises:** anything that differs from what the team thinks or what the live product shows.

Every item has a `Code` source with the file path. If the code is unclear, say so and add a question for the engineers rather than guessing.

## What the data shows (optional)

- Say what data, from when, how many records, and who sent it.
- **Totals, percentages, medians only.** Never an individual's row. State "No one's personal details appear on this page."
- Facts: a big number with the end of a sentence under it ("**58%** have never booked a second class…").
- Then what each finding means for the design.
- The source card says exactly how the numbers were worked out, so someone could check them.

## Ideas (optional)

- Order from smallest to biggest change, or group them ("Small changes to what's there" / "New features").
- Each: a size tag, a name, what it is, **Why it might work**, **What it needs** (data, code, people). Optionally a mock-up in `img/`.
- Set-aside ideas stay, with `is-aside` and a line on why. They stop the same idea coming back.
- Give each idea its own `id` and `data-nav-sub` so it shows in the nav and can be linked.

## The plan (optional)

Where we'd start and in what order, as numbered steps: what we'll do, what we'll learn, when (or "No date yet"). Say why this order.

## What we've decided (core)

If nothing has been decided yet, say so in one empty-state line and what the first decision is likely to be.

Newest first. Each decision has a date, the decision as one sentence, **Why**, **Instead of** (the options we turned down), **Agreed by** (who, and where), **Revisit if**, and a source.

Only record real decisions, made by someone who could make them. "We discussed X" isn't a decision. If a decision changes, add `superseded` to the old one (it gets crossed out) and add the new one at the top, saying what it replaces.

## Questions for the team (core)

- Group them by topic, each group with its own `id` and `data-nav-sub`.
- Keep the question in the words it was asked in.
- Say who should answer it. For a question not asked yet: "Not asked yet · for the engineers".
- Status, using these classes and labels:
  - `is-open` → "Not asked yet · for <who to ask>"
  - `is-waiting` → "Waiting on <name>"
  - `is-partly` → "Partly answered" (say what's still missing)
  - `is-yes` → "Answered"
- When answered: the answer in plain words, then **What this means for us:** (the design consequence), then a source for each part of the answer. If the answer came from several places (a person and the code), show both chips.
- The tally counts itself.
- New questions that come from reading the code or data go in the same section, under a group such as "Raised by the code".

## Risks and limits (optional)

Things that could stop the project working, or that we can't change: a vendor that won't share code, a policy, a deadline, missing data. Each with a level (High, Medium, Low) and what's being done about it.

## Sources (core)

A table of every source used anywhere on the page: what it is, where (file path, repo and branch, channel and date), and what it was used for. Paths and names only; never copy private files into the record.

## Updates (core)

Newest first, one line each: the date and what changed in plain words ("Dana answered the three data questions; ideas 3 and 5 set aside as a result."). Keep about the last 15 lines.

---

## Writing style, in short

- Short sentences. One idea each.
- Say what something means for the design, not only what it is.
- Use the product's own words for its things (screen names, states), and explain them once.
- Numbers: digits, with the unit ("4,210 members", "2 a week").
- Dates: "6 November 2026", or "6 November" within the same year.
- No hype, no filler ("leverage", "seamless", "robust"), no exclamation marks.
- "We" is the design team. Name people when it matters who said or decided something.
