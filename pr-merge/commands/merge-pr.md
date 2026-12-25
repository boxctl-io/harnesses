---
description: Commit, push this branch, open a pull request and merge it once its checks pass
---
Commit any outstanding work on the current branch (refuse if it is the default
branch), push it with `git push -u origin HEAD`, and open a pull request with
`gh pr create`. The body needs a "## Summary" of what changed and what is left
undone. Wait for its checks with `gh pr checks --watch`. If they all pass,
merge with `gh pr merge --squash --delete-branch`; if one fails, fix it and
wait again, or leave the pull request open and say why. Print the PR URL and
whether it is merged.
