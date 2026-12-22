# Skills

A small, opinionated set of agent skills for shipping software with an AI coding agent: sharpen the idea, write it down once, build it in slices, and review each slice as a small pull request.

Seventeen skills, one workflow, one documentation file. Setup is two questions, and nothing in the skills assumes a language, framework, or repo layout. Works with Claude Code, Codex, and any agent that reads `SKILL.md` files from `.agents/skills/`.

Based on [mattpocock/skills](https://github.com/mattpocock/skills), with pieces from [pstack](https://github.com/cursor/plugins/tree/main/pstack). See [How this differs from the original](#how-this-differs-from-the-original) for what changed and why.

---

## Table of contents

- [What a skill is](#what-a-skill-is)
- [Install](#install)
- [The workflow](#the-workflow)
- [Skills reference](#skills-reference)
- [The documentation model](#the-documentation-model)
- [Conventions the skills assume](#conventions-the-skills-assume)
- [How this differs from the original](#how-this-differs-from-the-original)
- [Credit and license](#credit-and-license)

---

## What a skill is

A skill is a folder with a `SKILL.md` file: a prompt with frontmatter that tells the agent when to use it and what to do. The agent loads it on demand, either because you typed `/skill-name` or because the task matched its description.

Two kinds live in this repo:

- **User-invoked** (`disable-model-invocation: true`): you call them explicitly, like `/implement` or `/to-spec`. They take actions with consequences, so the agent never picks them on its own.
- **Model-invoked**: the agent reaches for them when the task fits, like `/review` when you ask for a review or `/domain-modeling` when a term changes. You can still call them by name.

Each skill folder also carries an `agents/openai.yaml` so the same skill works in Codex without changes.

---

## Install

Skills are personal. A project does not track them in git; each developer keeps their own copy, so two people on one repo can run different skill sets without conflict. Add `.claude/skills/` and `.agents/skills/` to the project's `.gitignore`, except for any skill that documents the project itself.

### Option A: the `skills` CLI (any agent)

```bash
npx skills@latest add Diegoav87/skills
npx skills update -y        # later, to pull the latest
```

This copies the skills into the agent directories it detects in your project.

### Option B: sync from a local clone (Claude Code, Windows)

Clone the repo once, then copy it into any project with the script it ships:

```powershell
git clone https://github.com/Diegoav87/skills.git C:\path\to\skills
C:\path\to\skills\sync.ps1 C:\path\to\project
```

The script copies every skill into the project's `.claude\skills`, replaces old copies, removes skills that no longer exist here, and never touches skills the project has that did not come from this repo. Rerun it after any change to the clone.

### Then, once per repo

```
/setup-skills
```

It asks two questions: where issues live (GitHub, local markdown files, or something you describe) and whether to keep the default label names. It writes `docs/agents/issue-tracker.md` and adds a short `## Agent skills` block to your `CLAUDE.md` or `AGENTS.md`.

If the project already has documentation in another shape (ADRs, architecture docs, design docs), it offers to retire it: domain terms move into `GLOSSARY.md`, unbuilt plans go to the tracker, and the old files are deleted in their own commit.

---

## The workflow

Everything routes off one question: **how big is the work?** Default to the shortest path that fits. If you forget the map, `/ask-skills` prints it.

```
Bug or one small change
  └── /implement ──► one pull request ──► you review and merge

Feature that is one reviewable change
  └── /grill-with-docs ──► /implement ──► one pull request

Feature that needs several slices
  └── /grill-with-docs ──► /to-spec ──► /implement <spec> ──► a pull request per slice
        ──► you review and merge each into the spec branch ──► final pull request into main

A plan too big for one grilling session
  └── /wayfinder ──► one decision per session ──► /to-spec per piece ──► /implement <spec>

You had to correct the agent for something that will happen again
  └── /retro, before you clear the session, or /retro <spec> after its review

An idea you cannot work on now
  └── file it as a two-line issue labelled needs-grilling; pick it up later

A plan whose decisions belong partly to someone else
  └── /grill-with-docs ──► questionnaire issue ──► answers ──► resume the grill ──► /to-spec
```

The full flow, step by step:

1. **`/grill-with-docs`**. The agent interviews you about the plan in rounds. Each round asks every question whose answer does not depend on another open question, with a recommended answer for each. Big decisions get their own question; small ones collapse into a defaults list you accept in a word. As terms settle, it writes them into `GLOSSARY.md`. Nothing is built yet. If a question cannot be settled on paper, `/prototype` answers it with throwaway code. If a question is someone else's call, say so: the interview carries on with the rest, then pauses on a questionnaire issue holding what you settled and what the other person must decide.
2. **`/to-spec`**. Turns the conversation into a spec on your issue tracker. No new interview. It cuts the work into **slices** and shows you the list before publishing: each slice is one pull request you can review in one sitting and try by hand, with the slices it depends on. The list lives in the spec as a checklist.
3. **`/implement <spec>`**. An orchestrator creates a **spec branch** and hands each slice to a subagent in its own git worktree. Every slice goes through the same loop: build, run the checks, commit, agent review, fix, run the checks again, open a pull request against the spec branch. A slice starts only when the slices it depends on are merged. The rest build in parallel, except two that edit the same module or both add a database migration, which go one after the other.
4. **You review each pull request** on GitHub. Its body has a "How to review" section: the two or three places to read first, what to skip, and how to try it. Comment on lines and submit the review, or run `gh pr checkout <n>`, try it, and tell the agent what to fix. CI runs on the pull request while you read.
5. **You merge the slice** into the spec branch when you accept it. `/implement <spec>` then starts whatever that unblocked.
6. **The spec ends** with a closing review of the whole branch against the spec and one pull request from the spec branch into the **base branch**: the repo's default unless you or the spec name another. You try the whole feature and merge. The base branch only ever receives a finished feature.
7. **`/retro <spec>`**. Reads your review comments and the sessions that built the spec, and proposes checks and rules so the next spec gets fewer comments.

**Stopping and resuming.** The orchestrator keeps no state of its own. The spec's checklist and the pull requests say which slices are merged, in review, interrupted, ready or blocked. Stop anywhere, turn the machine off, and run `/implement <spec>` in a new session: it reads the state and carries on.

---

## Skills reference

Each entry says who invokes the skill, what it does, and then the same thing in plain words.

### The main flow

**`grill-with-docs`**, invoked by you. Runs `grilling` with `domain-modeling` active, so the interview keeps the glossary current.
In plain words: the agent asks you questions about what you want to build, and writes down the words you agree on as it goes.

**`to-spec`**, invoked by you. Turns the current conversation into a spec on the tracker, labelled `spec`, with its slices as a checklist you approve. If the work is one reviewable change, it tells you to skip it. Handles wide refactors as expand, migrate, contract.
In plain words: it writes up what you just discussed as one issue, and cuts it into pieces that can each be built, reviewed and tried on their own. It records which piece has to be merged before which.

**`prototype`**, invoked by the agent. Throwaway code that answers one design question: an HTML file that drives a state model through hard cases, or several UI variations on one route. Lands on a throwaway branch; main keeps only the decision.
In plain words: when talking cannot settle whether a design is right, the agent builds a quick disposable version so you can click through it and decide.

**`implement`**, invoked by you. Builds a spec slice by slice with subagents, or one small change inline. Each slice is built, checked, reviewed by the agent and fixed, then opened as a pull request. It reads its state from the spec and the pull requests, so a later session resumes it.
In plain words: it builds the work in small pieces and puts each one on GitHub for you to review. It only builds a piece when the pieces it needs are already accepted.

**`pr`**, invoked by you, and used by `implement` for every slice. Pushes the branch and opens a pull request. The body has a summary visual, a "How to review" guide ranked by risk, before and after evidence from real runs, a one-way or two-way door call with the blast radius, and the issue it closes or is part of.
In plain words: it writes a pull request that tells the reviewer where to look first, what to skip, and how to try it. Merging is still yours.

**`flow-map`**, invoked by you. Traces existing code from its entry points to its effects, then draws it: state diagrams, sequence diagrams and a write map in one self-contained HTML page, every arrow cited to a `file:line` in an evidence table, dated with the commit it traces. Ends with the surprises: what the code does that the docs and tests leave unsaid.
In plain words: when a flow is too tangled to hold in your head, it reads the code for you and draws what actually happens, with a pointer to the line behind every arrow. Run it before grilling a change to that flow.

**`review`**, invoked by the agent. Three-axis review of a diff since a fixed point, each axis in its own subagent and reported separately: **Standards** (repo conventions plus a fixed smell baseline), **Spec** (does it do what was asked), and **Correctness** (bugs, edge cases, security, and whether the new behaviour is tested well). For diffs that touch shared code, a fourth block names the one fact the change is safe because of and proves it by running code.
In plain words: three fresh reviewers look at the change. One asks "is this written the way this project writes code", one "does it do what the spec asked", one "where does it break". If the change touches something other code depends on, a last check says what could break elsewhere and how sure it is.

### Language and interviews

**`domain-modeling`**, invoked by the agent. Sharpens the project's terms as you design and keeps them in one `GLOSSARY.md` at the repo root.
In plain words: it keeps a list of what the project's words mean, and which words to avoid. When the code calls something by a different name, the glossary says so.

**`grilling`**, invoked by the agent. Interview to stress-test a plan, in rounds over the decision tree. Big decisions get their own question, small ones collapse into a defaults list. A decision that belongs to someone outside the session is deferred: the interview pauses on a questionnaire issue and resumes when the answers are in.
In plain words: the questioning engine behind `grill-with-docs`. Use it alone for a decision that touches no code. When a question is your boss's call, it writes your boss a questionnaire instead of guessing.

**`wayfinder`**, invoked by you. For a plan too big for one grilling session. Charts a map issue on the tracker holding the destination, the decisions so far, the fog of questions not yet sharp enough to ask, and what is out of scope. Each open question becomes a child ticket typed grilling, prototype, research, or task, with blocking links, and each session settles one. Questions that belong to someone else collect in one questionnaire per map while the rest of the map moves on. When the map clears, it proposes which specs to write.
In plain words: when a plan needs many sittings to decide, this keeps the open questions on the tracker, settles them one session at a time, and shows what is left. It only plans; building starts at `/to-spec`.

### Around the session

**`research`**, invoked by the agent. Delegates reading to a background agent that works from primary sources and writes a cited note, dated and naming the versions it checked. Notes are never updated; newer findings get a new note.
In plain words: you ask a question, an agent reads the official docs in the background and leaves a dated note. The date is there because research goes stale fast.

**`retro`**, invoked by you. Looks back at a session, or at a whole spec and its pull requests, and proposes changes to the agent's environment: an automated check for a mechanical mistake, a rule in `CODING_STANDARDS.md` for a judgement call, a glossary entry, a pointer to a hard-to-find file. Applies only the ones you pick, and shows each new check failing on the real mistake first.
In plain words: when you had to correct the agent, in the session or in a pull request review, this makes the repo stop the same mistake next time. Use it only for mistakes that will come back.

**`wait-what`**, invoked by you. Four lines from upstream: the agent re-pitches its last message with context, in Simplified Technical English and the glossary's terms.
In plain words: when an explanation did not land, this asks for it again in simple words.

**`ask-skills`**, invoked by you. The router. Tells you which skill or flow fits your situation, and what to do at the boundary between two phases of work.
In plain words: the map. When you do not know what to run, run this.

**`writing-for-agents`**, invoked by the agent. Rules for any text an agent will read: skills, `CLAUDE.md`, pointed-to docs. Loaded when creating or editing a skill.
In plain words: how to write instructions so an agent follows them the same way every time. Used when editing this repo.

**`unslop`**, invoked by the agent. Cuts AI tells from any text you will read: filler, hedging, fancy words, em dashes, chatbot phrases. Copied from pstack.
In plain words: makes the agent's writing read like a person wrote it. Fires on answers, summaries, docs, and comments.

### Setup

**`setup-skills`**, invoked by you. One-time repo configuration: issue tracker and labels. Offers to retire documentation in another shape.
In plain words: run once per project. It asks two questions and writes the small file the other skills read.

---

## The documentation model

One file: **`GLOSSARY.md`** at the repo root, monorepos included. It holds the project's domain terms, one or two sentences each, with the words to avoid and the code's name for the term when it differs:

```md
**Fletero** (`carrier`):
Whoever offers the transport and owns the vehicles. A person or a company.
_Avoid_: transportista, proveedor, socio
```

`domain-modeling` creates it the first time a term settles and rewrites an entry when its meaning changes. It holds terms and nothing else.

Everything else has a home that changes with it:

- **A decision being made** lives in the conversation, or in a wayfinder ticket when the plan outgrows one conversation, then in the spec.
- **A decision that's built** lives in the code. The agent reads code faster than it reads a description of it.
- **A reason the code can't show** goes in a comment beside the code it governs, and is deleted with it.
- **A rule for the whole repo**, one an agent would otherwise break, goes in `CLAUDE.md` as a convention.

Why only a glossary: an earlier version of these skills kept an `ARCHITECTURE.md` and a `CONTEXT.md` at every level of the repo, updated by every ticket. In a real project the architecture files grew with the number of tickets rather than the size of the system: two thirds of the commits over six weeks touched them, one reached 1,100 lines, and parts went stale. The glossary in the same project stayed short and useful. Terms change rarely, and the code can't tell an agent that the business says "fletero" for what the code calls `carrier`, and never "transportista".

Two kinds of file are snapshots and say so: research notes and flow maps open with the date and the versions or commit they describe, and are never updated.

---

## Conventions the skills assume

- **The agent pushes its own branches; merging is yours.** `/implement` and `/pr` push the branches they create and open pull requests from them. Branches are brought up to date by merging. Merging a pull request, rebasing, amending, force-pushing, and committing on `main` are yours.
- **The base branch receives finished features.** Slices merge into a spec branch; one pull request takes the spec branch into the base branch at the end.
- **CI runs the full integration suite.** Locally, `/implement` and `/pr` run the typecheck, lint, the unit tests and the integration tests a change affects. They run the full suite locally only when CI can't.
- **Comments are about the code beside them.** They explain non-obvious logic and the reasons the code can't show. No pointers to specs, tickets, or issue numbers. Written in plain words, because comments are text you read.
- **Issue tracker.** GitHub Issues through the `gh` CLI, local markdown files under `.scratch/`, or anything you describe once. `docs/agents/issue-tracker.md` says which, and the skills follow it.
- **A pull request is the state of a slice.** No label says a slice is in progress or waiting for review: its pull request is open or merged, and the spec's checklist follows it. One state label remains, `needs-grilling`, with two kinds, `bug` and `spec`, plus five `wayfinder:` kinds for a map and its ticket types.
- **`.scratch/` is scaffolding**, not record. On a local tracker, specs and wayfinder maps live there, and the directory is gitignored.
- **`docs/research/`** holds research notes, unless the repo already keeps them elsewhere.

---

## How this differs from the original

This started as a fork of [mattpocock/skills](https://github.com/mattpocock/skills), which ships 31 skills plus 9 in progress across four directories. This repo keeps 15 of them, adds two (`flow-map`, and `unslop` from pstack), and flattens everything into a single namespace. The reasoning behind each change:

**Fewer skills.** A skill you do not use is not free. It is one more thing the agent can reach for, and one more thing you have to remember exists before deciding it does not apply. Dropped: the `in-progress/` skills, the `misc/` skills (one-off tooling tied to a TypeScript setup), the productivity skills for prose and teaching, `triage`, built for an inbound issue queue, the skills for occasional upkeep (`improve-codebase-architecture`, `wizard`), `diagnosing-bugs`, which no bug here has needed, and `handoff`, which a spec that resumes from the tracker made unnecessary.

**No forced TDD.** Upstream's `implement` calls `tdd`, which confirms test seams with you and runs one test, one implementation at a time, with `codebase-design` for its vocabulary. Both are gone here. Where tests go is the repo's own testing doc; whether they are good tests is checked by `review`, which looks for tests that mock the project's own code or recompute what the code does. If test quality drops, `tdd` comes back with one line in `implement`.

**Slices are pull requests, not tickets.** Upstream splits a spec into ticket issues with `to-tickets` and builds them with `implement-spec` on one integration branch, reviewed at the end. Here the spec carries its slices as a checklist, `implement` opens one pull request per slice against a spec branch, and you review each as it lands. The spec and the pull requests hold all the state, so there are no tickets to keep true and any session can resume a spec. A slice waits for the slices it depends on to be merged, so a review that changes one never invalidates work built on top of it.

**A size gate at the front.** Upstream's recommended flow is always spec, then tickets, then implement. That generates ceremony for small work. Here, `/to-spec` checks first whether the work is more than one slice, and `/ask-skills` routes by size before anything else.

**A glossary and no ADRs.** Upstream records decisions as ADR files next to its glossary. ADRs pile up, and many go stale as the code moves on. Here there is only the glossary; decisions live in the spec while they are being built and in the code once they are. See [The documentation model](#the-documentation-model).

**Setup in two questions.** Upstream's setup also configures triage labels and a multi-glossary layout. Here it asks where issues live and whether to keep the label names, and supports local markdown specs for repos without GitHub.

**`implement` orchestrates.** Upstream's is seven lines. This one reads the state of a spec, runs every slice through the same loop (build, check, review, fix, pull request), says what the agent may do in git (push its own branches, merge to update them) and what it may not (rewrite history, merge a pull request unasked), and stops when you have something to review.

**`review` looks for bugs.** Upstream's `code-review` reviews on two axes, Standards and Spec. This one adds Correctness, a third reviewer for wrong logic, edge cases, security, and the quality of the new tests, plus a blast-radius block for changes to shared code. It is named `review` so Claude Code's built-in `/code-review` doesn't shadow it.

**Three labels instead of five triage states.** Upstream's labels serve a triage skill for issues from strangers. Here `needs-grilling` marks an idea waiting for an interview, and `bug` and `spec` make the bug list and the roadmap filterable. Everything else is the state of a pull request.

**`grilling` sorts by stakes and handles other people's decisions.** Upstream's grilling asks every currently askable question at once. The version here keeps that and adds a sort: load-bearing decisions get their own question, low-stakes ones collapse into a defaults list accepted in a word. When a question is someone else's call, the interview pauses on a questionnaire issue instead of a separate `to-questionnaire` skill; the questionnaire's structure is upstream's.

**`wayfinder` only plans, and waits on other people.** Upstream lets a map's Notes switch it into building, which is how agents end up writing production code in the middle of a map. Here a map produces decisions only. Questions owned by someone outside the session collect in one questionnaire per map, built on the grill's, and only the tickets they block wait. Research goes through this repo's `research` notes rather than throwaway branches. A cleared map proposes one spec per piece that can be built on its own, instead of one spec for everything.

**`pr` opens the pull request, and `retro` writes checks.** Upstream's `pr` is a body template the agent applies whenever it writes a PR. Here it pushes and opens the pull request, for you or for `implement`, and its body ranks the diff for the reviewer: what to read first, what to skip, how to try it. `retro` keeps upstream's categories and its split between automated checks and `CODING_STANDARDS.md`, adds glossary fixes, reads your pull request review comments, and takes from pstack's `correct` the rule that a new check must be seen failing on the real mistake.

**`flow-map` is new.** Before changing a complex flow you need to know what it does today, and docs and tests only tell part of it. The skill traces the code from entry points to effects and draws the result as diagrams in one HTML page, with every arrow backed by a `file:line`. A diagram without evidence is a guess that looks like a fact.

**Borrowed from pstack.** `unslop` as a skill. In `review`, the blast-radius block with its ladder of how sure a finding is. In `writing-for-agents`, the rule to state the instruction and skip the reason. pstack's mode skill, playbooks, principle files, and multi-model routing were reviewed and not taken.

`SYNC.md` records the commit of each source repo that every skill was last compared against, and the decision taken.

---

## Credit and license

Built on [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock, whose README says *"Hack around with them. Make them your own."* If you are starting from scratch, read the original first. It is more complete, and you may cut it differently than this repo did.

`unslop` is copied from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT), with a changed description. Ideas borrowed from pstack are listed above.

MIT. See [LICENSE](LICENSE).
