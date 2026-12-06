---
name: data-analysis
description: Analyzes data, diagnoses metric changes and writes data reports with a rigorous descriptive, diagnostic and predictive method — denominators declared first, no number without context, segments never silently merged, seasonality and confounders named, correlation never passed off as causation. Works with pasted tables, uploaded files, connected analytics or BI tools, database exports or dashboard links. Use whenever someone asks to analyze data, explain why a metric moved, or interpret quantitative results, in any language.
---

# Data Analysis

Produces structured analysis reports from data, whatever its source. The report covers three layers —
**descriptive** (what happened), **diagnostic** (why it happened), and **predictive** (what might happen next) —
and applies the same discipline across all three: establish what every number is measured against before
reporting the first result, never let a number stand without context, never merge groups that are structurally
different, name what's inflating or deflating a window before reading it, and say plainly when something is
estimated rather than measured. That discipline is what separates an analysis that holds up under a follow-up
question from one that doesn't.

## Works in any assistant

This skill assumes only that you can read the user's messages and write text. Use extra capabilities when they
exist: reading uploaded files, running code, querying a connected analytics tool, BI tool, spreadsheet or
database. When you can run code, compute every number in code (load the data, then aggregate, filter and
calculate there) instead of doing arithmetic in your head or reading values off a chart, and keep the code so
the numbers can be reproduced. When you can't run code, work only with the numbers you were given, show the
arithmetic for every derived value, and say that the figures were computed by hand.

## Language

Reply in the language the user writes in, and write the report in that language unless they ask for another.
Format numbers in the reader's locale (decimal and thousands separators, dates). Section names in the template
below are placeholders: translate them.

---

## Step 1 — Identify the data source and get the data

Ask where the data comes from if it isn't already clear from the conversation — don't assume a specific
product. Data can arrive as a table pasted directly into the chat, an uploaded file (CSV, spreadsheet, JSON
export), a connected tool available in the current session (an analytics platform, a BI tool, a spreadsheet
service, a database), or a link to a dashboard, board, or report.

If the user names a tool, check what's actually available in the session and use it to pull the underlying
values — not just a rendered chart or metadata. The analysis needs real numbers, including whatever the
base/denominator turns out to be (Step 2), not just a headline metric. If a URL or board name is given, extract
whatever identifier it needs (project ID, sheet ID, workspace) and ask for anything missing instead of guessing
at it.

If a file is uploaded, read it and parse it into a structured form before analyzing. If numbers are pasted
directly into the conversation, treat that as the dataset, and confirm your read of it — units, time grain,
what each column means — before moving on.

---

## Step 2 — Understand context and declare the base

Before the first result, confirm three things if they aren't obvious: what the data is tracking (behavior,
sales, engagement, something else), what time period it covers, and whether there's a specific question to
answer or this is open-ended. If the data makes this obvious, skip asking and state the assumption at the top
of the report instead.

Then, before anything else, establish what every number that follows will be measured against. This is the
practice that most changes how the rest of the report reads, so don't skip it even for a quick question.

Identify and name explicitly (not just use silently):

**Eligible base** — who is entitled to the thing being measured. **Active base** — who showed up at least once
in the window. **Engaged base** — who took at least one action that counts as value, not just presence.

State the ratio between them, broken out by segment where segments exist. Every metric in the report uses one
of these three as its denominator — never a denominator invented ad hoc for one section. If a comparison spans
periods where the base itself changed, use each period's own base and say so in the text rather than silently
reusing an old one.

If the data doesn't support a clean eligible/active/engaged split (a single pre-aggregated table, for
instance), use the closest reasonable approximation, say explicitly that it's an approximation in the Method
section of the report, and don't let it pass as the real thing.

---

## Step 3 — Run the three-layer analysis

Work through each layer in order — each one informs the next.

### Layer 1: Descriptive — What happened?

Open with the base from Step 2 — nothing below stands on its own without it.

Never report a raw number alone. Every value comes as a triplet: the absolute count, its percentage of the
subpopulation it belongs to, and its percentage of the total base — together, in the same sentence or table
row. A percentage change never appears without the two raw values behind it ("dropped 18% WoW, from 4,200 to
3,440," not "-18% WoW"). When one side wins on proportion and the other wins on absolute volume, say both in
the same sentence rather than picking one framing.

If the data contains structurally distinct segments — different tiers, different use cases, populations that
aren't just better/worse versions of each other — treat them separately from the start, not merged and split
later. Reopen any claim made on the aggregate by segment before it stands: if an effect is really coming from
one segment, say so explicitly ("true in aggregate, but the effect is almost entirely one segment — don't read
this as a general pattern"). If you do consolidate for a summary number, say in the text that the consolidation
is a deliberate choice, not the default.

If the data mixes reach (how many people touched something) with funnel (what fraction of those who started,
finished), keep them in separate sections with their own stated formulas, and don't sum or cross them. A table
where one person can appear on multiple rows needs an explicit note that the rows overlap and don't add to the
total.

Before reading any trend, establish the seasonal or structural baseline — where usage predictably rises or
falls on its own, independent of anything the product did. Misreading a calendar effect as a product effect is
one of the most expensive mistakes in this kind of analysis, so do this before the first trend claim, not as a
caveat after it. Compare like windows to like windows (a week against the same week last year, not just last
week), and label any partial period as partial everywhere it appears — never let it read as closed, and never
let it read as a drop.

Before trusting a filter or a cut, scan for dictionary problems: duplicate values that differ only by spelling
or case, legacy labels sitting alongside their replacement for the same thing, same-named properties from
different sources, junk categories that shouldn't be in the filter. If the underlying definitions are unclear
or contradictory, say so before drawing a conclusion that depends on them.

### Layer 2: Diagnostic — Why did it happen?

Before proposing a driver, locate where in the funnel the problem actually sits: compare completion rates
between groups. If everyone who enters converts at the same rate, the problem is upstream of entry, and no
amount of optimizing what happens after entry reaches the people who never showed up. Only after locating the
stage does a cause discussion make sense.

Partition the entire eligible base into exhaustive bands — including the zero band, the people who never
showed up at all. That group is usually the largest and the easiest to leave out, because it doesn't generate a
row in most standard views. Give it its own callout.

Compare every important number on four axes, not one: against the prior period, against the target, against
another relevant segment or cohort, and against the best period ever observed. A number checked against a
single reference is a weak reading. The historical peak is useful both as proof the result is achievable and as
a question — what conditions produced it, and are they reproducible now?

Before suspecting the team or the product, suspect the metric's definition. A one-time action tracked as if it
recurs, an item counted as overdue when it was only just opened, a low percentage that reflects a design
choice rather than a gap — rule these out first; it's a faster and fairer path to the real explanation.

Before concluding disinterest or a behavior problem, rule out an access barrier or a tracking failure. Zero
conversion or near-zero usage gets checked for instrumentation first, then for a blocking condition in the
product, and only then read as behavior. If low volume is explained by a product rule (a conditional flow, a
missing call-to-action), say that plainly before it becomes a diagnosis. Note whether the measured number is a
floor or a ceiling — without active promotion, an observed rate is conservative, not generous, and the report
should say which.

Where the data suggests a confounder — a calendar event, a mandatory flow, anything that inflates or deflates
a window independent of product behavior — name it in its own subsection before any reading that follows, and
give every subsequent read two versions: the total, and the organic version with the confounder removed.
Measure its weight by net effect: how many observations exist only because of it, in absolute terms and as a
percentage of the period. Apply the same logic when a single subpopulation is distorting an average — show the
number with and without it.

When two metrics move together, label it correlation, not cause, and write out the reverse-causation
hypothesis in full ("people who are already engaged may be more likely to use this, rather than this driving
engagement") rather than a one-line disclaimer. Report the strength with both a coefficient and a concrete
overlap statistic — how much of the top of one distribution coincides with the top of the other. When it
matters enough to act on, the corresponding next step is a controlled test or a same-point-in-cycle cohort
comparison, not another correlation.

### Layer 3: Predictive — What might happen next?

Anchor any projection on the de-confounded, clean series — seasonality applied on top of an inflated period
just multiplies the error. State the method in one sentence before the projection table, and run an absurdity
check before presenting a number: if the naive projection would blow past a physical or structural limit,
discard it and say why.

Don't deliver a single trend line. Give at least three reference points side by side — a conservative case, a
base case, and the actual value from the equivalent prior period as an anchor — and say which of the three is
most fragile and why. Where it matters, describe the shape of the curve, not just the total; a flat total can
hide a curve that's already turning down.

If a metric is going to look worse for structural reasons — not because anything got worse — name it and frame
it before it shows up cold in someone else's chart. Pairing the structural decline with the honest health
metric to watch instead is the difference between giving context and looking defensive later.

Prefer a range to false precision. Where the series is noisy, commit to a direction rather than a specific
number, and mark every derived or projected value as an estimate — reserve exact figures for what was actually
measured, not modeled.

Avoid overfitting to a short window — if the data period is too short for a reliable projection, say so instead
of projecting anyway.

---

## Step 4 — Give every data gap its own section

Each gap gets a short section of its own, separate from the findings — don't let it dissolve into a caveat
buried in another paragraph. Turn each one into a named task with an owner: standardize this property, define
the canonical event where the same thing has three different numbers today, add the cut that's missing. A gap
that's only reported and never turned into a task will still be a gap next quarter.

---

## Step 5 — Generate the report

Deliver the report where the user wants it. Ask if it isn't obvious:

| Destination | What to deliver |
|---|---|
| Chat | Markdown in the reply |
| The assistant's native document, sheet or dashboard surface, if one exists | Build it there; put the tables in a sheet when the reader will sort or filter them |
| A connected app (Notion, Google Docs, Confluence, a BI tool) | Write it through the connection if available; otherwise Markdown to paste |
| A file (.md, .docx, .pdf, .xlsx, .html) | Build the file if you can; charts as images or an HTML page only when you can render them from the real data |
| Slides | Hand the findings to a presentation skill or build a deck; keep the same numbers and caveats |

Use this structure:

```
# [Report Title] — [Date or Period]

**For:** [audience] · **Owner:** [responsible area] · **Period:** [window] · **Analysis date:** [today] · **Denominator:** [base used, from Step 2] · **Source:** [where the data came from, with a link if there is one]

## TL;DR
2–3 sentences. The most important thing the data says, and the most important thing to do about it.

## Method
One short paragraph: which base was used and why, what was excluded or de-confounded, what's estimated vs.
measured, and any approximation made because the ideal base or segment split wasn't available.

---

## Descriptive Analysis
### Base
Eligible / active / engaged, with the ratio between them.

### Key Metrics
| Metric | Absolute | % of subpopulation | % of total base | Change | Period |
|--------|----------|---------------------|-------------------|--------|--------|
| ...    | ...      | ...                 | ...               | ...    | ...    |

### Trends & Observations
[Narrative summary — seasonal baseline stated, partial periods labeled, segments kept separate.]

---

## Diagnostic Analysis
### Primary Drivers
[What's likely causing the trends, with the funnel stage and the four-axis comparison behind it.]

### Confounders & Anomalies
[Named confounder, with total vs. organic reading. Correlation labeled as correlation, with the
reverse-causation hypothesis written out.]

### Data Gaps
[Each gap as a named task with an owner — omit section if none.]

---

## Predictive Outlook
### Scenarios
| Scenario | Value | Basis |
|----------|-------|-------|
| Conservative | ... | ... |
| Base | ... | ... |
| Same period last year (actual) | ... | ... |

### Risks
[Including any metric that will drop by construction, framed in advance.]

### Opportunities

---

## Recommended Next Steps
- [ ] [Concrete action 1]
- [ ] [Concrete action 2]
- [ ] [Concrete action 3]
```

**Formatting rules:**
- Bold the single most important number or insight in each section.
- Keep the TL;DR genuinely short — if it's longer than 3 sentences, cut it.
- "Recommended Next Steps" should be actionable, not generic ("investigate X" is bad; "run a cohort analysis on
  users who churned in week 2" is good).
- Omit sections that have no relevant content rather than filling them with filler.
- Never invent, round up or "fill in" a value to complete a table. A missing number is written as missing and
  goes to Data Gaps.

**Charts (only when they add something a table doesn't):**
- One message per chart; the title states the finding ("Signups fell 18% after the pricing change"), not the
  variable name.
- Line for trends over time, bar for comparisons between categories, never pie charts with more than 3–4 slices.
- Bars start at zero. Partial periods are visibly marked. Confounded windows are annotated on the chart.
- Label axes with units; use the same color for the same segment across every chart in the report.
- Build charts from the real data (code or a native chart tool), never from estimated values.

---

## Edge cases

**Data is too sparse for predictive analysis**: Do descriptive and diagnostic only, and say explicitly that the
window is too short for a projection.

**User asks a specific question** (e.g. "why did signups drop last week?"): Lead with the diagnostic layer
targeting that question, then fill in descriptive context as needed. Skip the predictive layer unless it's
directly relevant.

**Data from multiple sources**: Fetch all of them, align on the same time period and the same base definition,
and note any discrepancy between sources before analyzing — don't quietly pick one.

**A connected tool returns only a chart or metadata, not underlying values**: Look for a way to query the
underlying data directly instead of reading off a rendered chart. If the tool genuinely can't return raw
values, ask the user to export the data manually.

**No user-level detail to build eligible/active/engaged bases** (a single pre-aggregated table, for instance):
Use the closest available approximation, say so explicitly in the Method section, and don't let it pass as the
real base.

**No history to establish a seasonal baseline**: Say so directly, treat any trend read as provisional, and
note what window of history would be needed to do this properly next time.
