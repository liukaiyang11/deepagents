# Feature branch workflow demo

This file records a safe practice run of the repository's feature branch
workflow. The shared integration branch in the example is `test`; production
changes normally target the branch selected by the maintainers.

```bash
# Refresh and update the integration branch.
git fetch origin
git switch test
git pull --ff-only origin test

# Create a repository-compliant development branch.
git switch -c <github-username>/docs/git-workflow-demo

# Inspect, stage, and commit only the intended files.
git status
git diff
git add .github/GIT_WORKFLOW_DEMO.md
git commit -m "docs(repo): add Git workflow practice guide"

# Integrate concurrent changes from the shared branch.
git fetch origin
git merge origin/test

# Run the affected Python package's checks instead of `npm test`.
make -C libs/deepagents test

# Publish the development branch.
git push -u origin <github-username>/docs/git-workflow-demo
```

Before merging, open a pull request from the development branch into `test`.
Use `git status`, `git log --oneline --graph --decorate --all`, and the pull
request diff to inspect how the local and remote branches relate.
