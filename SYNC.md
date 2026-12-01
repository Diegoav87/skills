# Sync record

Last reviewed commit per reference repo, and the decision per skill. Update this whenever a comparison is done.

## mattpocock/skills

- Reviewed at: `fe3b143` (2026-11-30)
- Last full comparison: 2026-12-01, every skill below.

| Our skill | Upstream path | Decision |
|---|---|---|
| to-spec | skills/engineering/to-spec | Unchanged upstream since `49dd158`. Ours rewritten (2026-12-01): the spec carries its slices as a checklist with the spec branch and dependencies, approved by the user; the gate is "more than one slice"; testing follows the repo's testing doc with no separate seam confirmation; paths to existing code allowed; `ready-for-agent` dropped. Ours keeps: waiting on an open questionnaire, the `spec`/`needs-grilling` labels, lean user stories. |
| to-tickets | skills/engineering/to-tickets | Removed (2026-12-01). A slice is a pull request, not an issue; the slicing rules (tracer bullets, prefactor first, wide refactors as expand, migrate, contract) moved into to-spec. Upstream's changes at `fe3b143` (parent title in the Parent section, Parent optional) not needed. |
| review | skills/engineering/code-review | Taken at `fe3b143`: sub-agents start with a fresh context window. Ours adds (2026-12-01): a slice of a spec is judged against that slice. Ours keeps the Correctness axis, `file:line` on every finding, review without a tracker file, and the blast-radius block. |
| tdd | skills/engineering/tdd | Removed (2026-12-01). implement no longer forces the loop or confirms seams; where tests go is the repo's testing doc, and review's Correctness brief checks for tests that mock the project's own code or recompute the code. Re-add from upstream if test quality drops. |
| codebase-design | skills/engineering/codebase-design | Removed (2026-12-01): only tdd called it. Upstream's change (fresh context in DESIGN-IT-TWICE) not needed. |
| implement | skills/engineering/implement | Rewritten (2026-12-01). Upstream is seven lines; its change at `fe3b143` (commit before review, fixes on top) is how ours already worked. Ours: two routes (a spec by slices through an orchestrator and subagents, or one change inline); state read from the spec's checklist and the pull requests so any session resumes; one slice loop (build, check, commit, review, fix, check, pull request against the spec branch); strict blocking; a note on memory in place of a subagent cap; closing review and the pull request into `main`. Dropped: the tdd call, ticket labels, the parent checklist of tickets, the reading guide (moved into pr). |
| implement-spec | skills/engineering/implement-spec | Not taken as a skill; its shape folded into implement (2026-12-01): an orchestrator, a fresh subagent per slice in its own worktree, sparse briefs made of pointers. Different from his: one pull request per slice reviewed by the user as it lands, instead of one integration branch reviewed at the end; no merger subagent, the user merges. |
| resolving-merge-conflicts | skills/engineering/resolving-merge-conflicts | Removed (2026-10-19), as upstream did at `49dd158`: the agent resolves conflicts without it. |
| diagnosing-bugs | skills/engineering/diagnosing-bugs | Removed (2026-10-19): never used; bugs get fixed inside `/implement`. Re-add from upstream if a hard bug calls for it. |
| handoff | skills/productivity/handoff | Removed (2026-12-01): unused. A spec resumes from the tracker and the git host. claude-handoff (in progress) reviewed, not taken. |
| research | skills/engineering/research | Taken at `fe3b143`: the background agent starts with a fresh context window. Ours kept: dated notes under `docs/research/` unless the repo keeps them elsewhere, never updated; adds a short answer to the user. |
| wayfinder | skills/engineering/wayfinder | Upstream's only change at `fe3b143` is the fresh-context wording on its research subagents, which ours routes through `research`. Ours adds (2026-12-01): Notes hold a line and a link, so the map stays an index. Earlier decisions stand: plan only, one questionnaire per map, research through our notes, one spec per buildable piece. |
| triage, improve-codebase-architecture, grill-me, teach | skills/* | Reviewed 2026-09-28 and again 2026-12-01, not taken. `teach` is worth using from a separate learning folder, not from this repo. |
| wait-what | skills/productivity/wait-what | Adopted at `fe3b143` (2026-12-01), without the `GLOSSARY-MAP.md` mention. |
| to-questionnaire | skills/productivity/to-questionnaire | Not taken as a skill. Its document template folded into grilling/QUESTIONNAIRE.md at `c55ee46` (2026-10-04); the grill defers questions owned by someone else and pauses on a `needs-grilling` issue. |
| ask-skills | skills/engineering/ask-matt | Ours kept as the map, rewritten (2026-12-01) for specs, slices and pull requests, with how to stop and resume a spec. PHASE-BOUNDARIES.md loses the handoff option. wizard, reflect (pstack) not taken. |
| setup-skills | skills/engineering/setup-matt-pocock-skills | Ours (2026-12-01): the tracker templates describe a spec with its slices and the pull request operations; `ready-for-agent`, `in-progress` and `needs-review` retired; a rerun rewrites an earlier tracker file. Upstream at `fe3b143` reads the wayfinder frontier from the map's sub-issues, which ours already did. Not taken: GitLab template, triage labels, `domain.md`. |
| grill-with-docs | skills/engineering/grill-with-docs | His invocation line (2026-09-28); our description, now naming the glossary only (2026-10-18). |
| domain-modeling | skills/engineering/domain-modeling | Taken at `fe3b143`: bold other glossary terms inside a definition. Not taken: ADRs (his new rule on replacing an ADR when the code moves on doesn't apply) and `GLOSSARY-MAP.md`. Ours adds the code identifier in backticks and rewriting an entry in place. |
| pr | skills/engineering/pr | Unchanged upstream since `49dd158`. Ours (2026-12-01): also reached by implement for every slice, with a base and a test run passed in; the body gains "How to review" (read first, then, skip, try it); `Part of` on a slice, `Closes` on the last pull request. |
| retro | skills/engineering/retro | Unchanged upstream since `49dd158`. Ours adds (2026-12-01): the user's pull request review comments as a source, and a whole spec with its subagent sessions. Earlier: a language category, one-offs dropped, only what the user picks, prove-the-check-fails from pstack's `correct`. |
| prototype | skills/engineering/prototype | Copied verbatim at `c55ee46` (2026-09-28); upstream unchanged at `fe3b143`. |
| grilling | skills/productivity/grilling | Taken at `fe3b143`: the fact-finding sub-agent starts with a fresh context window. Blended (2026-09-28): his rounds, frontier and question format; our stakes sort and defaults list. |
| writing-for-agents | skills/productivity/writing-for-agents | Copied at `c55ee46` (2026-09-28) with SKILL-MECHANICS.md; upstream unchanged at `fe3b143`. Ours adds two Pruning lines taken from pstack's authoring-a-skill playbook. |
| chief-of-staff, software-factory, perfect-docs, loop-me, setup-ts-deep-modules, writing-* (all in progress) | skills/in-progress/* | Reviewed 2026-12-01, not taken. software-factory's rule that a run's only memory is the tracker and the git host is the idea behind implement's resume. |

## cursor/plugins (pstack)

- Reviewed at: `6b78e9f` (2026-10-19), sparse checkout of `pstack/` only
- Last full comparison: 2026-10-19, for the skills below. Rewordings of skills we didn't take aren't tracked.

| Our skill | pstack path | Decision |
|---|---|---|
| blast-radius | skills/blast-radius | Not copied; its certainty ladder and one-safety-fact rule folded into review (2026-09-28). |
| tdd | skills/tdd | Not copied; two rules were folded into our tdd, removed 2026-12-01. |
| architect, interrogate, show-me-your-work, no-comments | skills/* | Reviewed 2026-09-28, not taken. |
| correct | skills/correct | Not copied; its prove-the-check-fails rule and twice-is-a-class bar folded into retro (2026-10-19). |
| unslop | skills/unslop | Copied at `ecc249f` (2026-09-28). Ours: model-invoked, with a trigger description. Body unchanged; re-diff on each sync. |
| sharpen, in-your-own-words, ketchup, benchmark-checklist, create-formal-verification-skill, principle-explain-the-number | skills/* | Added upstream since `ecc249f`; reviewed 2026-10-19, not taken for now. |
