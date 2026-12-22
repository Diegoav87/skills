---
name: to-spec
description: "Turn the current conversation into a spec with its slices and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-skills`.

Passed a wayfinder map and a piece of it, the source is the map instead of the conversation: read the map, then the answer on every closed ticket that piece rests on. Link the map in Further Notes.

## First, check a spec is worth it

A spec earns its cost when the work is **more than one slice**, or someone other than this session will build it. If it is one reviewable change, skip this skill and `/implement` from the conversation.

A spec fixes decisions, so it waits for all of them. If the interview paused on a questionnaire and any question in it is still unanswered, stop and point the user at that issue; resume the grill once the answers are in.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the vocabulary in `GLOSSARY.md` throughout the spec.

2. Decide where the feature is tested. Follow the repo's testing doc when it has one. Otherwise prefer the seams tests already use, at the highest point that still reaches the behaviour. The decision goes in Testing Decisions.

3. Cut the work into **slices**, as [Slices](#slices) describes, and show the user the list: each slice's title, what it delivers, and what it depends on. Iterate until they approve it. The slices become the pull requests they review.

4. Write the spec using the template below, then publish it to the project issue tracker with the `spec` label. If the spec came from an issue labelled `needs-grilling`, remove that label from it.

Include a section only when it has real content; omit empty ones rather than writing "N/A".

## Slices

A **slice** is one pull request: a tracer bullet the user can review in one sitting and try by hand.

- Each slice cuts a narrow but complete path through every layer it needs (schema, API, UI, tests), and works end to end once merged.
- One idea per slice. A slice that carries two is two slices.
- A slice is a **two-way door**: reverting its merge undoes it. Whatever can't be reverted (a data migration, a contract something outside the repo consumes, a message sent) is a **one-way door**: give it its own slice, as late as the work allows, and mark it.
- Prefactoring comes first, in its own slice: make the change easy, then make the easy change.
- **Depends on** lists only the slices that must be merged before this one can start. Slices with no dependency between them are built in parallel, so cut along lines that let them be. Two slices that both add a database migration, or both edit the same module, can't be built side by side: make the later one depend on the earlier one.
- A **wide refactor** (one mechanical change that breaks call sites across the codebase) can't land as a vertical slice. Sequence it as expand, migrate, contract: add the new form beside the old; move the callers over in batches, one slice each; delete the old form in a last slice that depends on every batch.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

Cover every capability the feature delivers, enough to fix scope. Drop stories that restate each other.

## Implementation Decisions

The decisions that were made, grouped under a heading per area when there are many: modules built or modified and their interfaces, schema changes, API contracts, rules and their edge cases, architectural decisions.

Point at existing code by path where a builder would otherwise hunt for it. Leave code that doesn't exist yet unnamed and unwritten.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts.

## Testing Decisions

- What is tested at which level, and the reason for anything above the lowest level
- Prior art for the tests (similar tests in the codebase)
- What is verified by hand, and in which slice

## Slices

Branch: `<the spec branch, named for the feature>`
Base: `<the branch it is cut from and merges into; the repo's default unless the user or the repo's instructions name another>`

- [ ] 1. **<title>**: <what works end to end once this is merged>. Depends on: none.
- [ ] 2. **<title>**: <what works end to end once this is merged>. Depends on: 1.
- [ ] 3. **<title>**: <what works end to end once this is merged>. Depends on: 1, 2. One-way door: <what can't be reverted>.

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>

`/implement` builds the slices and keeps the checklist true: it adds each slice's pull request to its line and ticks the box when that pull request merges.
