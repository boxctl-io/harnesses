# pr-merge

`pr-only`, except that Claude merges its own pull request once the checks
pass. Nobody reviews the change first, so use it where the checks are what
you trust: your own repositories, small tasks.

    onctl board add --harness pr-merge "..."
    onctl agent --harness pr-merge

It still never force-pushes, never pushes to the default branch and never
merges past a failed check (`--admin` is denied). The deny rules in
`managed-settings.json` match command text, not intent, as `pr-only`'s do:
required checks and branch protection on `main` are what hold.
