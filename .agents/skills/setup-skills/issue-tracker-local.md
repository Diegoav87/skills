# Issue tracker: Local markdown

Specs for this repo live as markdown files under `.scratch/`, which is gitignored.

## Layout

- One directory per feature: `.scratch/<feature-slug>/`.
- The spec is `.scratch/<feature-slug>/spec.md`. Its `## Slices` section names the spec branch and lists the slices as a checklist.
- A raw idea waiting for an interview is `.scratch/<slug>.md` with a `Status: needs-grilling` line.
- A paused grill's questionnaire is `.scratch/questionnaire-<slug>.md`.

## Operations

- **Publish**: create the file, and its directory if needed.
- **Fetch the spec**: read the file at the path the user passed.
- **Slices**: each slice is a branch cut from the spec branch. Without a git host there are no pull requests: a slice's line gains its branch name once the work is committed, `- [ ] 2. … (feat/checkout-2-apply-coupon)`, and its box is ticked once the user has merged that branch into the spec branch (`git branch --merged <spec-branch>`).
- **Comments**: append to the bottom of the file under a `## Comments` heading.

## Wayfinding operations

Used by `/wayfinder`. The map is a file with one file per ticket beside it.

- **Map**: `.scratch/<effort-slug>/map.md`.
- **Ticket**: `.scratch/<effort-slug>/issues/<NN>-<slug>.md`, numbered from `01`, with a `Type:` line holding `research`, `prototype`, `grilling`, or `task`. Resolved tickets stay: the map links them.
- **Blocking**: a `Blocked by:` line listing ticket numbers. A ticket is unblocked when every ticket it lists is resolved.
- **Claim**: add `Status: claimed` and save, before any other work. Release by removing the line.
- **Waiting on an owner**: a `Waiting on: <owner>` line, removed when the answer is posted.
- **Frontier**: ticket files with no `Status:` line, no unresolved blocker, and no `Waiting on:` line; lowest number first.
- **Resolve**: append the answer under an `## Answer` heading, set `Status: resolved`, then add the gist and link to the map's Decisions so far.
- **Reopen**: remove the `Status:` line and note the conflict under `## Comments`.
