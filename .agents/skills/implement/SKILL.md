---
name: implement
description: "Build a spec slice by slice, or one small change, and open a pull request for each piece."
disable-model-invocation: true
---

Build what the user points at: a spec, an issue, or a change settled in this conversation. Running this skill is the user's permission to push the branches it creates and to open pull requests from them.

If the work contradicts the code or a convention in `CLAUDE.md`, stop and say so before building.

## The base branch

The **base branch** is where the finished work merges. Take it from the user's message, then from the spec's Slices section, then from the repo's agent instructions or your memory of this project; only then is it the repo's default branch. Name it in your first report.

## Pick the route

- **A spec with a `## Slices` checklist** → [Build a spec](#build-a-spec).
- **One change** (a bug, an issue, something settled in this conversation) → it is a single slice. Create a branch from the base branch and run [The slice loop](#the-slice-loop) yourself.
- **Work that needs several slices and has no slice list** → stop and send the user to `/to-spec`.

## Build a spec

You are the **orchestrator**. Subagents build the slices; you hold the state and move it. The state lives on the tracker and the git host, never in this conversation, so any session that runs this skill on the same spec carries on from where the last one stopped.

### 1. Read the state

Fetch the spec. Its Slices section names the **spec branch** and lists each slice with what it depends on. If the spec branch doesn't exist, create it from the base branch and push it. Otherwise, when the base branch has moved, merge it into the spec branch, run the checks, and push.

List the pull requests against the spec branch, in every state, and the branches named after it. Put each slice in one state:

- **Merged**: its pull request is merged into the spec branch.
- **In review**: its pull request is open.
- **Interrupted**: its branch exists and has no pull request.
- **Ready**: not started, every slice it depends on is merged, and it **overlaps** no slice that is being built or in review.
- **Blocked**: a slice it depends on isn't merged yet, or it overlaps one that is being built or in review.

Two slices **overlap** when both add a database migration, or both edit the same module. Judge it from the spec and the code before starting either, and tell the user which slices wait for which. The same holds for single changes built side by side.

Make the checklist match: a slice's line carries its pull request once one exists, and its box is ticked once that merges.

Done when every slice has a state and the user has seen the list.

### 2. Move every slice that can move

- **In review, with review comments nobody answered**: read every one, line comments included (they come from the pull request's review-comments API, which `gh pr view` leaves out). Hand them to a subagent on the slice's branch: fix them all, run the checks, push once, reply on each thread with what changed.
- **In review, behind the spec branch**: check every open pull request for conflicts after each merge, before the user finds them. Update only the one the user will merge next: merge the spec branch into it, run the typecheck and the affected tests, push. The others wait their turn, since each push runs CI again.
- **In review, based on a slice that has merged**: point it at the spec branch (`gh pr edit <n> --base <spec-branch>`) before the user merges it.
- **Interrupted**: hand it to a subagent that continues from the branch's last commit.
- **Ready**: hand it to a subagent.

A slice starts only when every slice it depends on is merged into the spec branch. Slices that are Ready together run in parallel.

Before starting subagents in parallel, weigh the machine: each one runs a typechecker and a test suite. Start fewer when memory is short, and run one heavy suite (integration, end-to-end) at a time on the whole machine.

Start each subagent with a fresh context window, in its own git worktree, on a branch cut from the spec branch and named after it and the slice (`feat/checkout-2-apply-coupon`). Brief it with pointers: the spec, its slice, its branch, and the absolute path of this file in the main checkout, with the instruction to follow [The slice loop](#the-slice-loop) as the builder. Tell it to run the repo's worktree setup command first, when its docs name one.

When the user asks you to go on past a slice they haven't merged, you may stack: base the new slice on the unmerged one, and say in both pull requests which merges first.

### 3. Hand the slices to the user

Stop when nothing can move without the user. Report, for each open pull request: its link, what to read first, and `gh pr checkout <n>` to try it locally. Then say what happens next: they comment on GitHub or tell you here what to change, they merge a slice's pull request into the spec branch when they accept it, and they run `/implement` on the spec again, or say so here, to continue. Either one restarts step 1.

### 4. Finish the spec

When every slice is merged:

1. Merge the base branch into the spec branch. Run the suites that CI doesn't run on a pull request, such as the ones it keeps for after a merge; CI runs the rest on the pull request of step 3.
2. Run one closing review in a subagent with a fresh context window: the whole spec branch against the spec, for requirements still missing, behaviour nobody asked for, and slices that don't fit together. Findings that hold up become one more slice, through the same loop.
3. Open the pull request from the spec branch into the base branch, as [`../pr/SKILL.md`](../pr/SKILL.md) describes, with `Closes` for the spec. Its body lists the slice pull requests. The user tries the whole feature and merges it.

## The slice loop

Every slice goes through this loop. In a spec, the subagent is the **builder**. It does steps 1 and 2, then stops and reports back with its commits and open questions, before any pull request exists. The orchestrator does step 3, because the review starts subagents of its own, and sends the findings to the same builder, which does steps 4 to 6. For a single change you do all of it.

1. **Build.** Write the plainest code that does the job: a person reviews every slice. Put tests where the repo's testing doc says; without one, test each new behaviour through the interface its callers use. Run the typecheck and the affected tests as you go. Commit as you go, so an interrupted run loses little.
2. **Check.** Run the typecheck, lint, the unit tests, and the integration tests the change affects. Leave the full integration suite to CI on the pull request. When CI can't run, run it here once, in step 4. Fix and rerun until it passes, then commit.
3. **Review.** A slice of one or two files: review it yourself against the slice, for bugs and obvious smells. Anything larger: call the Skill tool with "review", passing the base branch as the fixed point and the spec and its slice as the spec source.
4. **Fix.** Fix every finding that holds up, commit, and run again the checks of step 2 that the fixes can affect.
5. **Leave the documentation true.** Update `GLOSSARY.md`, as the `domain-modeling` skill describes, only when the slice introduced a domain concept or changed what a term means. Where code carries a reason it can't show, write that reason in a comment beside it, in plain words, naming no spec, issue, or slice.
6. **Open the pull request** once it is final: every question to the user is answered, and the latest base is merged in. If an open pull request overlaps it, wait for that one to merge. A push after opening pays for a second CI run, so group later fixes into one push. Open it against the base, as [`../pr/SKILL.md`](../pr/SKILL.md) describes. The run from step 4 is its evidence. Add the pull request to the slice's line in the spec.

The builder reports back in a few lines: the pull request, each review finding it left unfixed and why, and anything it found that contradicts the spec or another slice.

## Git

Push only branches this skill created. Bring branches up to date by merging; history is never rewritten (no rebase, no amend, no force push). Merging a pull request is the user's, unless they tell you to merge it.

Where the repo has no GitHub remote, a slice ends at its commits: report the branch, and the user merges it into the spec branch.
