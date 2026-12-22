---
name: ask-skills
description: Ask which skill or flow fits your situation. A router over the skills in this repo.
disable-model-invocation: true
---

# Ask Skills

You don't remember every skill, so ask. Before stating what a skill does or recommending a step be skipped, read that skill's SKILL.md: the summaries here are for orientation only.

## The one decision that sets the route: how big is the work?

Default to the shortest path that fits.

- **Bug or one small change** → `/implement`. It builds the change on a branch, reviews it, and opens one pull request against the base branch.
- **Feature that is one reviewable change** → `/grill-with-docs` to sharpen it, then `/implement` right here. The conversation is the spec.
- **Feature that needs several slices** → the main flow below.
- **A plan too big for one grill**: the tree keeps widening, or whole branches wait on research, prototypes, or other people → `/wayfinder`, in the grill's session if one is running, so it charts from what's settled. It records the open decisions as tickets on the tracker and settles one per session. When the map clears, `/to-spec` per piece it proposes, then the main flow from step 3.
- **An idea you can't work on now** → file it as a two-line issue labelled `needs-grilling`, plus `bug` if it's a defect. `/grill-with-docs` picks it up later; `/to-spec` retires the label.
- **A grill blocked on someone else's answer** → say whose call it is and keep going. The grill pauses on a questionnaire issue labelled `needs-grilling`, holding what you settled and what they must. Once the answers are in, say so here or run `/grill-with-docs` on the issue; it asks only what the answers unblocked, then `/to-spec`.

## The main flow: a feature in several slices

1. **`/grill-with-docs`**: sharpen the idea by interview, in rounds; low-stakes calls get batched. Settled terms go into `GLOSSARY.md`.
2. **`/to-spec`**: the conversation becomes a spec on the tracker. You approve its **slices**: each one is a pull request you can review in one sitting, with what it depends on.
3. **`/implement <spec>`**: an orchestrator builds the slices in subagents. Each slice is built, checked, reviewed by the agent, fixed, and opened as a pull request against the **spec branch**. A slice starts only when what it depends on is merged; the rest build in parallel, except two that edit the same module or both add a database migration, which go one after the other.
4. **You review each pull request** on GitHub while the next one builds: read the "How to review" section first, comment on lines, submit the review. `gh pr checkout <n>` puts it on your machine to try. Tell the agent to fix what you found, or run `/implement <spec>` again and it picks the comments up.
5. **You merge the slice** into the spec branch when you accept it. `/implement <spec>` starts whatever that unblocked.
6. **When every slice is merged**, `/implement <spec>` runs a closing review and opens the pull request from the spec branch into its base branch. You try the whole feature and merge.
7. **`/retro <spec>`**: turns your review comments into checks and rules, so the next spec gets fewer of them.

Keep steps 1 and 2 in one context window. Step 3 can start fresh: everything it needs is in the spec.

**Stopping and resuming.** The state of a spec is its checklist and its pull requests, so you can stop anywhere, close the session, and run `/implement <spec>` later, in any session.

## Other starting points

- **A repo that hasn't used these skills** → `/setup-skills` once. It also offers to retire documentation in another shape.
- **A refactor that touches many files, or removing something used everywhere** → `/to-spec`. It sequences a wide refactor as expand, migrate, contract, one slice each.
- **A branch another session or person left** → `/review` against `main`, then continue from what it reports.
- **A branch you built by hand and want reviewed on GitHub** → `/pr`.
- **A flow too tangled to explain before you change it** → `/flow-map` on it. It traces the code and draws it, every arrow cited. Then `/grill-with-docs` with the map in context.
- **A design question the interview can't settle on paper** → `/prototype`: throwaway code that answers one question. Feed the verdict back into the grill or the spec.
- **An explanation from the agent that didn't land** → `/wait-what`. It re-pitches it with context, in simple English.
- **You had to correct the agent for something that will happen again** → `/retro`, in the same session before you clear. Skip it when the session went fine or the mistake was a one-off.

## Pulled in by other skills, callable on their own

- **`/grilling`**: the interview engine behind `/grill-with-docs`. Alone, for a decision that touches no code.
- **`/domain-modeling`**: sharpens the project's terms and keeps `GLOSSARY.md` current.
- **`/review`**: three sub-agents review a diff since a fixed point, reported separately: Standards, Spec, Correctness.
- **`/research`**: a background agent reads primary sources and leaves a dated note with citations.
- **`/unslop`**: cuts AI tells from text you will read.
- **`/writing-for-agents`**: the rules for editing a skill or a `CLAUDE.md`.

## Phase boundaries

A phase is a chunk of work: the grilling, the implementation, the review. At the boundary between two, four options, tried in this order; the first yes wins:

1. **Continue**: the next phase needs this conversation as its source (grilling → to-spec is the standard case), or there's room left. Costs nothing.
2. **`/clear`**: nothing here matters to what's next. A published spec makes this true for `/implement`.
3. **Subagent**: the task is scoped tightly enough to run without you.
4. **`/compact`**: the default, at the bottom because the three above are cheaper. Pass it what the next phase needs: `/compact we're going to QA this area`.

Decide at the boundary, never mid-phase. The reasoning behind each branch: [PHASE-BOUNDARIES.md](PHASE-BOUNDARIES.md).
