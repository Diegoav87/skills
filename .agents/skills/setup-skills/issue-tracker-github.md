# Issue tracker: GitHub

Specs for this repo live as GitHub issues, and each slice of a spec as a pull request. Use the `gh` CLI for every operation; it infers the repo from `git remote -v`.

## Operations

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies. This is what "publish to the issue tracker" means.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`. This is what "fetch the spec" means.
- **List issues**: `gh issue list --state open --label <label> --json number,title,labels`.
- **Comment**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: `gh issue close <number> --comment "..."`
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`. Without sub-issues, add the child to a task list in the parent body and put `Part of #<parent>` at the top of the child body.
- **Mark an issue blocked by another**: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`. A database id comes from `gh api repos/<owner>/<repo>/issues/<n> --jq .id`, never the `#number`. Where dependencies aren't available, put `Blocked by: #<n>, #<n>` at the top of the child body.

## Specs and slices

A spec is one issue labelled `spec`. Its `## Slices` section names the spec branch and lists the slices as a checklist; each slice is built as one pull request against that branch.

- **Slice pull requests**: `gh pr list --base <spec-branch> --state all --json number,title,state,headRefName,mergedAt`.
- **What the user said in review**: `gh pr view <n> --json reviews,comments` for the review summaries and the conversation, and `gh api repos/{owner}/{repo}/pulls/<n>/comments` for the comments on lines.
- **Try a pull request locally**: `gh pr checkout <n>`.
- **Keep the checklist true**: a slice's line gains its pull request once one is open, `- [ ] 2. … (#57)`, and its box is ticked once that merges. Where the checklist and the pull requests disagree, the pull requests win. Edit with `gh issue edit <spec> --body-file <file>`.
- The spec closes when the pull request from the spec branch into its base branch merges. An agent never closes it.

## Wayfinding operations

Used by `/wayfinder`. The map is an issue; its tickets are its sub-issues.

- **Map**: `gh issue create --label wayfinder:map`.
- **Ticket**: a sub-issue of the map (see **Make an issue a sub-issue of a parent**) with one `wayfinder:<type>` label.
- **Blocking**: as in **Mark an issue blocked by another**.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write. Release with `--remove-assignee @me`.
- **Waiting on an owner**: a `Waiting on: <owner>` line at the top of the body, removed when the answer is posted.
- **Frontier**: the map's sub-issues (`gh api repos/<owner>/<repo>/issues/<map>/sub_issues`) that are open, carry a `wayfinder:<type>` label, and have no open blocker, no assignee, and no `Waiting on:` line. First in map order wins.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then add the gist and link to the map's Decisions so far with `gh issue edit <map> --body-file <file>`.
- **Reopen**: `gh issue reopen <n> --comment "<the conflict>"`.

## Labels

One **state** label says an issue still needs an interview; the skills apply and remove it, so it never needs updating by hand. **Kind** labels say what an issue is and never change. Edit the strings if this tracker uses others.

| Label | Kind | Applied by | Removed by |
|---|---|---|---|
| `needs-grilling` | state | the user, filing a raw idea; `/grilling`, pausing on a questionnaire | `/to-spec`, when it publishes the spec |
| `bug` | kind | whoever files it | never |
| `spec` | kind | `/to-spec`, on the spec issue | never |
| `wayfinder:map` | kind | `/wayfinder`, on the map | never |
| `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, `wayfinder:task` | kind | `/wayfinder`, one on each ticket | never |

Useful queries:

- Ideas waiting for an interview: `gh issue list --label needs-grilling`
- The roadmap: `gh issue list --label spec`
- What is waiting for the user's review: `gh pr list --state open`
- Plans being charted: `gh issue list --label wayfinder:map`
