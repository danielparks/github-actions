# Commit and generate a PR if there are changes to the working tree

```yaml
name: weekly-update

on:
  schedule:
    - cron: "0 12 * * 5" # Every Friday at 12:00 UTC (5am PDT / 4am PST).
  workflow_dispatch:

# Writes to PRs and workflows are done with secrets.WORKFLOW_UPDATE_TOKEN.
permissions: {}

concurrency:
  group: ${{ github.workflow }}
  cancel-in-progress: true

jobs:
  update:
    name: update
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          # zizmor: ignore[artipacked] no archive; needed for git
          persist-credentials: true
          token: ${{ secrets.WORKFLOW_UPDATE_TOKEN }}
      - uses: suzuki-shunsuke/pinact-action@b1a1f46bb10f2908950d95f626ca8cc109e2cf7d # v3.1.0
        with:
          update: true
          skip_push: true
          github_token: ${{ secrets.WORKFLOW_UPDATE_TOKEN }}
      - name: Open PR if changed
        uses: danielparks/github-actions/pr-if-changed
        with:
          branch: weekly-update
          commit-message: Weekly dependency update.
          token: ${{ secrets.WORKFLOW_UPDATE_TOKEN }}
```

You must either:

- Supply a token with **write** access to **contents** and **pull requests**. PRs created this way will run PR checks normally.
- Enable “Allow GitHub Actions to create and approve pull requests” (In your repo under Settings → Actions → General). However, PRs created this way will not run PR checks.

  You can enable “Allow GitHub Actions to create and approve pull requests” via the command line with:

      gh api --method PUT '/repos/{owner}/{repo}/actions/permissions/workflow' \
        --field can_approve_pull_request_reviews=true
