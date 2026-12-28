---
name: go-all-in
description: Use when the user requests /go-all-in or confirms the spec in /beast-mode.
disable-model-invocation: true
---

# Go All In

Work through the user's tasks on your own until the PR is merged and deployed.
Always open a PR, even for a new app. If the repo has no remote, stop and ask where to push first.

Commit each finished task or milestone with one concern per commit.
Follow [`consolidate`](../consolidate/SKILL.md) at each milestone, or once before the PR for a small task. Check that every user request is covered in the branch diff.

Before opening the PR, follow [`prove-it`](../prove-it/SKILL.md) for every change to behavior or UI.
If it returns `NOT PROVEN` without identifying a defect, stop and report the missing evidence. For verified failures, follow [`quick-fix`](../quick-fix/SKILL.md) and run `prove-it` again (up to 2 fix rounds). If it still fails, stop and show the user what is left.

Create and push the PR using the `pr-it-ty` skill, then follow [`satisfy-ci`](../satisfy-ci/SKILL.md).
If `satisfy-ci` changes behavior or UI, run `prove-it` again on the touched flows. For a verified failure, follow [`quick-fix`](../quick-fix/SKILL.md) once and rerun `prove-it` before pushing. Stop and report anything still unproven.
After pushing proof fixes, run `satisfy-ci` once more. If that changes behavior or UI again, stop and tell the user what is left.

Stop without merging or deploying and tell the user what is left if any skill hits its limit or leaves open issues, questions or topics that need user input.
Otherwise, merge the PR automatically and deploy the change when the project has a deploy step, unless the user said not to.

End with the PR status lines from `pr-it-ty`, which skills ran and every cause raised twice for the `never-again` skill.
