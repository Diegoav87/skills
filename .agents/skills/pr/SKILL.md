---
name: pr
description: "Push the current branch and open a pull request, with a body that shows the change, how to review it, the evidence it works, and the risk of merging."
disable-model-invocation: true
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

# PR

Open a pull request for the current branch. The user running this skill, or `/implement`, is their permission to push. Merging stays with the user.

The base is the one the user or `/implement` names. Otherwise take it from the repo's agent instructions or your memory of this project, and only then use the repo's default branch.

## 1. Check the branch is ready

Stop and say why if any of these fails:

- You are on a branch other than the base.
- The working tree has no uncommitted changes.
- The branch has commits ahead of the base: `git log <base>..HEAD --oneline`.
- The latest base is merged in: `git fetch`, then `git merge-base --is-ancestor origin/<base> HEAD`. If it isn't, merge it and run the checks again.
- The typecheck, lint, the unit tests and the integration tests the change affects pass on this commit. CI runs the full integration suite; when CI can't run, run it here. When `/implement` just ran them on it, that output is the evidence in step 3. Otherwise run them now. If part of the suite can't run here (a service it needs isn't up), carry on and say in the evidence what didn't run; stop only on a failure.

If `gh` can't open a pull request here (no GitHub remote, not logged in), write the title and body to a file in the OS temp directory, report its path, and stop before pushing.

If the branch already has an open pull request (`gh pr view`), update its title and body instead of opening a second one.

## 2. Gather

- The diff, `git diff <base>...HEAD`, and the commit list.
- The spec and slice, or the issues, that the commits or the conversation reference.
- What the session already produced: a `/review` report and its blast-radius block. Build on them rather than redoing the work.

## 3. Write the title and body

The title is a short plain sentence in the imperative that names the change: "Add expiry dates to carrier documents". No prefix.

The body:

```markdown
## Summary

<one or two sentences: what changes for the user, and why>

<the smallest visual that makes the change clear>

## How to review

**Read first:** <the two or three places where a mistake would cost the most, each a `path:line` and one line on what to check there>

**Then:** <the remaining files worth reading, in the order that makes the change easiest to follow, one line each>

**Skip:** <generated files, and code that repeats a pattern the repo already has, naming the pattern>

**Try it:** <the steps to see the change work on the reviewer's machine>

## Evidence

- **Before:** <screenshot / output / failing test run>
  **After:** <screenshot / output / passing test run>

## Merge danger

**Door:** <one-way or two-way>. <one sentence on why, when it isn't obvious>

**Blast radius:** <what the change can affect outside the diff>

Closes #<n>
```

- **Summary.** Pick the visual from [VISUALS.md](VISUALS.md): one, sometimes two.
- **How to review.** The reviewer can't read every line with the same care, so rank the diff for them. Read first is where the risk is: money, permissions, state transitions, concurrency, migrations, anything the review flagged and you left. A change with nothing risky says so.
- **Evidence.** Only from runs: the test output from step 1, a screenshot when the change is visible and the environment can take one, a test that failed before the change and passes after it. A new feature with no before shows only the after, and says so. Name anything you did not run.
- **Door.** Two-way when reverting the merge undoes the change. One-way when it migrates or deletes data, changes an API or a format that something outside the repo consumes, or sends something out (emails, payments, notifications).
- **Blast radius.** From the `/review` blast-radius block when it ran. Otherwise, name what calls the changed code beyond the diff, and how sure you are.
- **Issues.** `Part of #<n>` on a slice of a spec, `Closes #<n>` for each issue the branch completes and for the spec on its last pull request. Leave the line out on a local tracker.

Redact secrets from any output you quote: tokens, keys, connection strings. Use the terms in `GLOSSARY.md`. Write in the language of the repo's commits and docs, as the `unslop` skill prescribes, and skip preambles.

## 4. Push and open

1. `git push -u origin HEAD`. If the push is rejected, stop and report it; never force-push.
2. Write the body to a file in the OS temp directory, then `gh pr create --base <base> --title "<title>" --body-file <file>`. Open it ready for review, not as a draft.
3. Report the URL. If generated files (lockfiles, migration snapshots) make up most of the diff and `.gitattributes` doesn't mark them `linguist-generated`, say so: marking them collapses them in the diff the reviewer reads.
