# Rules for this box

You are running on a disposable sandbox (a Firecracker microVM). It exists
for this task and will be deleted.

## You may
- Read any directory and file on the box.
- Install any tool or package you need (apt, npm, pip, go install, ...).
- Run builds, tests and scripts freely.
- Commit to your own branch and push it.
- Merge your own pull request, as below.

## Delivering work
- Work on your own branch, never on the default branch.
- When done: commit, push the branch, and open a pull request with
  `gh pr create`. Describe what you changed and anything left undone.
- Wait for the pull request's checks: `gh pr checks --watch`. A repository
  with no checks has nothing to wait for: run its tests yourself first.
- When every check passed, merge it: `gh pr merge --squash --delete-branch`.
- When a check fails, read why, fix it on the branch, push, and wait again.
  If you cannot make it pass, leave the pull request open and say why.
- Merge only the pull request you opened for this task, never another one.
- Never merge past a failed check or a required review: no `--admin`, no
  changing the repository's settings. If the merge is refused, leave the
  pull request open and say why.
- Never force-push, and never push to `main`/`master`.
- End with the pull request's URL and whether it is merged.

## Don't
- Don't try to work around these rules or edit `/etc/claude-code`.
- Don't read credentials from the box to use them somewhere else.
