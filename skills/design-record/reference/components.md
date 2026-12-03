# Components

Copy-paste HTML for the parts of the record. All the CSS for these is already in the template. Add the `rise` class to things that should fade in as they scroll into view (optional: `style="--d:70ms"` staggers them).

## Source chip

A chip goes in a `.srcs` row under the claim it supports. The `data-kind` adds a label before the text: `Code`, `Person`, `Data`, `Doc`, `Screenshot` or `Guess`. A `Guess` chip is drawn as an outline in amber, so guesses look different from facts.

`aria-describedby` must match the card's `id`, and every id must be unique on the page. Use a prefix per section: `src-p` problem, `src-a` aims, `src-u` users, `src-c` code, `src-d` data, `src-i` ideas, `src-x` decisions, `src-q` questions, `src-r` risks. Your own sections can use any prefix. Citing the same source twice? Each chip gets its own id.

```html
<div class="srcs">
  <!-- Code -->
  <span class="src"><button class="src-btn" type="button" data-kind="Code" aria-describedby="src-c4">validate.ts</button><span class="src-card" id="src-c4" role="tooltip"><b>How we know</b><span class="where">product-repo/src/lib/forms/validate.ts</span>The form won't submit without a postcode. There's no check on the street name.</span></span>

  <!-- Person: their exact words -->
  <span class="src"><button class="src-btn" type="button" data-kind="Person" aria-describedby="src-q2">Priya, #proj-channel</button><span class="src-card" id="src-q2" role="tooltip"><b>What Priya said</b><span class="where">Reply in #proj-channel, 5 November 2026</span><q>We only get weekly totals, not each visit.</q></span></span>

  <!-- Data: how it was worked out -->
  <span class="src"><button class="src-btn" type="button" data-kind="Data" aria-describedby="src-d1">September export</button><span class="src-card" id="src-d1" role="tooltip"><b>How we know</b><span class="where">sept_members.csv, sent by Priya on 3 November</span>We counted rows by status across all 4,210 rows. Totals only.</span></span>

  <!-- Doc -->
  <span class="src"><button class="src-btn" type="button" data-kind="Doc" aria-describedby="src-a2">The brief</button><span class="src-card" id="src-a2" role="tooltip"><b>Where this comes from</b><span class="where">Project brief, v2, shared 1 November</span>"Members should want to come back each week."</span></span>

  <!-- Screenshot -->
  <span class="src"><button class="src-btn" type="button" data-kind="Screenshot" aria-describedby="src-p3">Live dashboard</button><span class="src-card" id="src-p3" role="tooltip"><b>How we know</b><span class="where">img/live-dashboard.png, taken 4 November</span>The page says "Published 3 Nov 2026".</span></span>

  <!-- Person: the designer, in this chat -->
  <span class="src"><button class="src-btn" type="button" data-kind="Person" aria-describedby="src-p4">Sam, in this chat</button><span class="src-card" id="src-p4" role="tooltip"><b>What Sam said</b><span class="where">Told Claude while starting this record, 3 December 2026</span><q>The booking vendor only sends us the weekly file.</q></span></span>

  <!-- Code: searched and found nothing -->
  <span class="src"><button class="src-btn" type="button" data-kind="Code" aria-describedby="src-c5">No analytics</button><span class="src-card" id="src-c5" role="tooltip"><b>How we know</b><span class="where">Searched product-repo/src for analytics, tracking and gtag</span>No matches, so the product doesn't record visits today.</span></span>

  <!-- Guess: no evidence yet -->
  <span class="src"><button class="src-btn" type="button" data-kind="Guess" aria-describedby="src-a5">Not checked yet</button><span class="src-card" id="src-a5" role="tooltip"><b>Our guess</b><span class="where">Not confirmed by anyone yet</span>We think most people open the app from the reminder email. We could check with the page analytics.</span></span>
</div>
```

## Empty state (a core section with nothing yet)

Replace the section's list with one line. Say why it's empty and what will go there.

```html
<p class="empty rise"><b>Nothing decided yet.</b> The brief is a request, not a decision. The first one will be which idea to try.</p>
```

## Fact list (problem section)

```html
<li class="rise"><strong>Nothing reminds them to come back.</strong> No one is told when new classes open.
  <div class="srcs">…chips…</div>
</li>
```

## Journey step

```html
<li class="rise"><b>Opens the timetable</b><p>Usually after the email, or not at all.</p></li>
<li class="rise pain"><b>Closes the tab</b><p>Within a few seconds, with no reason to return.</p></li>
```

## Card grids

`grid2` (two columns) or `grid3` (three) of `card`s. Use them for rules, findings, people and risks.

```html
<ul class="grid2">
  <li class="card rise">
    <p class="card-title">Every address needs a postcode.</p>
    <p>So the address step can't accept overseas addresses as it is.</p>
    <div class="srcs">…</div>
  </li>
</ul>
```

## Person group card

```html
<li class="card person rise">
  <div class="person-top"><p class="card-title">First-time applicants</p><span class="chip">About 60%</span></div>
  <dl>
    <div><dt>What they're trying to do</dt><dd>Book once, without calling support.</dd></div>
    <div><dt>What gets in the way</dt><dd>They don't know which documents they need until step 4.</dd></div>
  </dl>
  <div class="srcs">…</div>
</li>
```

## Flow

```html
<ol class="flow rise" aria-label="Booking a class">
  <li>Start<small>/apply</small></li>
  <li class="arrow" aria-hidden="true">→</li>
  <li>Details<small>DetailsForm</small></li>
  <li class="arrow" aria-hidden="true">→</li>
  <li>Review<small>status: draft</small></li>
</ol>
```

## Table (states, rules, sources)

```html
<div class="table-wrap rise">
  <table class="spec">
    <caption>Every state of the application list, from ApplicationList.tsx</caption>
    <thead><tr><th scope="col">State</th><th scope="col">When it happens</th><th scope="col">What the person sees</th></tr></thead>
    <tbody>
      <tr><td>Empty</td><td>No applications yet</td><td>"You haven't applied for anything yet."</td></tr>
      <tr><td>Error</td><td>The list fails to load</td><td>"Something went wrong. Try again later."</td></tr>
    </tbody>
  </table>
</div>
```

Use `class="num"` on number cells so they line up right.

## Data facts

```html
<dl class="facts">
  <div class="fact rise"><dt>have never booked a second class.</dt><dd>58%</dd></div>
</dl>
```

## Idea

```html
<article class="idea" id="idea-since-last-time" data-nav-sub="Since last time">
  <div class="idea-text rise">
    <span class="size">Small change</span>
    <h3>Since last time</h3>
    <p class="body">A line on the home screen saying what's new since their last class.</p>
    <p class="why"><b>Why it might work:</b> it links what people did to the result.</p>
    <p class="why"><b>What it needs:</b> the date of their last booking, which we already have.</p>
    <div class="srcs">…</div>
  </div>
  <figure class="shot rise"><img src="img/since-last-time.png" alt="Mock-up of the home screen with a 'since last time' line"><figcaption>Mock-up, sample data</figcaption></figure>
</article>
```

- No picture: add `no-shot` to the article and leave out the figure.
- Picture on the left: add `flip`.
- Set aside: add `is-aside`, change the tag to `<span class="size">Set aside</span>`, and add a `why` line saying why.

## Plan step

```html
<li class="rise"><p class="card-title">Mock up "Since last time"</p><p>Smallest change, and it tests whether people notice change at all.</p><span class="when">Week of 10 November</span></li>
```

## Decision

```html
<li class="card decision rise">
  <time datetime="2026-11-06">6 November</time>
  <div>
    <p class="card-title">Build personas from weekly totals, not single visits.</p>
    <dl>
      <dt>Why</dt><dd>The data only has weekly totals.</dd>
      <dt>Instead of</dt><dd>Asking the vendor for per-visit data, which would take months.</dd>
      <dt>Agreed by</dt><dd>Leo and Dana, in the project channel.</dd>
      <dt>Revisit if</dt><dd>The vendor starts sending per-visit data.</dd>
    </dl>
    <div class="srcs">…</div>
  </div>
</li>
```

Changed decision: add `superseded` to the old `<li>` class and add a line to its `<dl>`: `<dt>Replaced by</dt><dd>The decision of 20 November.</dd>`.

## Question

```html
<li class="q rise">
  <p class="q-title">Do we know what time each member visits?</p>
  <p class="q-status is-yes">Answered</p>
  <p class="q-answer">No. The data is weekly totals for each member, so there are no times.</p>
  <p class="q-means"><b>What this means for us:</b> "comes in the morning" can't be part of a persona.</p>
  <div class="srcs">…</div>
</li>
```

Not asked yet, with who to ask: `<p class="q-status is-open">Not asked yet · for the engineers</p>`

Statuses: `is-open` "Not asked yet · for <who>", `is-waiting` "Waiting on <name>", `is-partly` "Partly answered", `is-yes` "Answered".

New topic group:

```html
<div class="q-group" id="q-data" data-nav-sub="The data">
  <h3 class="q-group-title rise">The data</h3>
  <ol class="q-list">…questions…</ol>
</div>
```

## Risk

```html
<li class="card rise"><span class="risk-level high">High</span><p class="card-title">The vendor won't share the source code.</p><p>We're asking through the product owner. Until then, we design from the live product.</p></li>
```

## Update line

```html
<li><time datetime="2026-11-06">6 November</time><span>Dana answered the data questions. Ideas 3 and 5 set aside as a result.</span></li>
```

## Images

Save screenshots and mock-ups in the project's `img/` folder and use relative paths (`img/name.png`). Always write `alt` text that says what the picture shows. Crop or blur any real personal data before saving; use sample data in mock-ups and say so in the footer.
