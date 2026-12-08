## Plan formats

`docs/plans/README.md` carries these formats, adapted to the project. Plans hold no live status; task checkboxes exist so any session can resume the work.

**`MILESTONE.md`**

```markdown
# M01 — [Title]

🎯 Outcome — [what the user can play, demo or use when this milestone is done]
📦 Scope — ✔ in · ✖ out
✅ Done when — [observable checks, including the user's own playtest or review]

## Features
- F01 — [title] — [one line]
- F02 — [title] — [one line]

## Notes
[Risks, open questions this milestone answers, links to the brief.]

## Outcome
[Filled when the milestone is done: what is now true, what moved to later milestones, brief or convention changes it led to.]
```

**`FEATURE.md`**

```markdown
# M01/F02 — [Title]

🎯 Goal — [what the feature does, one or two lines]
🧭 Design — [key choices, data shapes, interfaces; link the brief or conventions instead of repeating them]
📦 Scope — ✔ in · ✖ out

## Options
- **A — [approach]** — [how it works] · ➕ [strengths] · ➖ [costs, limits] · fits: [pillars or constraints it serves or strains]
- **B — [approach]** — …
- Recommended: [A or B, and why for this project]
- **Chosen:** [option] — [the user's reason, in a line]

## Implementation plans
- I01 — [title] — [one line]
- I02 — [title] — [one line; planned later]

## Outcome
[Filled when the feature is done.]
```

**Implementation plan (`I01-<slug>.md`)**

```markdown
# M01/F02/I01 — [Title]
Kind: build | spike · Implementer: agent | user | split · Depends: [IDs or —]

🎯 Goal — [the checkable result]
📚 Context — [links to FEATURE.md, the brief, conventions, related plans; files to read first]
📦 Scope — ✔ in · ✖ out

## Tasks
- [ ] T1 — [title] · files: [paths] · verify: [command or check] → [expected]
- [ ] T2 — …

✅ Done when — [what is true when the plan is complete; the user's check if one is needed]

## Outcome
[Filled at the end: what changed (files, commits), evidence (see *Verification and evidence*), deviations from the plan and why, findings, follow-ups for the user's tracker, proposed convention, brief or skill changes.]

## Walkthrough
[Filled at the end, for the user to read:]
- **What it does now:** [the behavior, in a few lines, from the user's side]
- **How it fits together:** [the flow at runtime: what calls what, where the data lives, in order]
- **Where to look:** `path/File` — [the class, function or asset and its role] · …
- **Features used:** [Feature](../../../TOOLBOX.md#feature) — [why it was the right tool here] · …
- **Try it:** [one or two things to change or observe that show how it works]
```

When an implementation, bug-fix or enhancement plan makes a choice of its own that its feature did not settle, it carries an `## Options` section in the same shape above its tasks. A feature or plan with only one reasonable approach says so in one line instead of inventing alternatives.

**Bug-fix plan (`B01-<slug>.md`)**

```markdown
# M02/B01 — [Title]
Fixes: M01/F02/I02 · Found: YYYY-MM-DD · Implementer: agent | user | split

🐞 Problem — [what happens] · Expected — [what should happen]
🔁 Repro — 1. … 2. … 3. …
🔍 Cause — [filled once found]

## Tasks
- [ ] T1 — [title] · files: [paths] · verify: [command or check] → [expected]
- [ ] T2 — Regression check: [the repro no longer reproduces; the original plan's checks still pass]

## Outcome
[As in an implementation plan. The walkthrough is short: why the bug happened, where the fix is, and the feature or pitfall behind it, linked to the toolbox.]
```

**Enhancement plan (`E01-<slug>.md`)**

```markdown
# M02/E01 — [Title]
Enhances: M01/F02/I01 · Implementer: agent | user | split

💡 Why — [what is lacking and what prompted it: playtest, feedback, a later feature]
🔧 Change — [what will be different]

## Tasks
- [ ] T1 — [title] · files: [paths] · verify: [command or check] → [expected]

## Outcome
[As in an implementation plan, walkthrough included.]
```

Markers: `🎯` goal or outcome, `🧭` design, `📦` scope, `📚` context, `✅` done when, `🐞` problem, `🔁` repro, `🔍` cause, `💡` why, `🔧` change; options `➕` strengths, `➖` costs; tasks `[ ]` open, `[x]` done, `[~]` dropped with a reason on the line.
