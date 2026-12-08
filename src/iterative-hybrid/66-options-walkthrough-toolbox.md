## Options, walkthroughs and the toolbox

Three habits keep the user in the decisions and let them learn from work an agent implemented. They apply whoever implements; the user can switch off walkthroughs and the toolbox at bootstrap or later, recorded in `docs/CONVENTIONS.md`.

**Options before a choice.** When a feature, or a plan inside one, can be built more than one reasonable way, the agent presents two or three options before drafting: how each works, its strengths and costs, and how it fits the brief's pillars and constraints. It recommends one. The user chooses, and the plan's `## Options` section records the options, the recommendation and the choice with its reason, so the record shows the road not taken. Options come from the stack's standard practice and its documentation, not invented alternatives; when there is only one sensible approach, say so in one line.

**A walkthrough at the end of each plan.** Written for the user to read against the code: what the work does now, how it fits together at runtime, where to look (files, classes, functions, assets), the features used and why each was the right tool here, and one or two things to try. It links toolbox entries instead of explaining a feature twice. It is part of the plan and frozen with it.

**The toolbox (`docs/TOOLBOX.md`).** One entry per engine, library or language feature the project uses, grouped by topic. It is the place to look a feature up later, and to remember that it exists when a new problem fits it.

```markdown
## [Feature]

**What:** [what it is and how it works, in two or three lines]
**Use it when:** [the situations it fits; when not to]
**Built in:** [plan IDs and paths where this project uses it]
**Nearby:** [related features and alternatives, each with a few words]
**Docs:** [official documentation link(s), checked when written]
```

At each plan's wrap-up the agent adds entries for features met for the first time and appends the plan to **Built in** on the entries it used again. Docs links point to official documentation and are opened when written; a link that cannot be checked is marked *unchecked*. The toolbox is a living record, not a rule set: entries need no approval, and they are corrected in place. The entry format matches the practice track template's toolbox, so a user who keeps both can merge or cross-reference them.
