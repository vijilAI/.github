# vijilAI/.github

Organization-wide community health files and reusable GitHub Actions workflows for Vijil repositories.

## Reusable Workflows

### DCO Sign-off Check (`.github/workflows/dco.yml`)

Verifies that every non-merge, non-bot commit in a pull request includes a valid `Signed-off-by: Name <email>` trailer per the [Developer Certificate of Origin (DCO) 1.1](https://developercertificate.org/).

To enable it in any `vijilAI` repository, add `.github/workflows/dco.yml`:

```yaml
name: DCO Check

on:
  pull_request:
    types: [opened, reopened, synchronize]

permissions:
  contents: read

jobs:
  dco:
    uses: vijilAI/.github/.github/workflows/dco.yml@main
```

Then require the `dco / Verify DCO Sign-off` status check in your branch protection rules or repository rulesets, and enable **Require contributors to sign off on web-based commits** in repository or organization settings.

### Community Contribution Label Notification (`.github/workflows/notify-community-label.yml`)

Mentions a maintainer (`@rpaik-vijil` by default) in a pull request comment when the `community contribution` label is added (safe for fork PRs via `pull_request_target` with no code checkout).

To enable it in any `vijilAI` repository, add `.github/workflows/notify-community-label.yml`:

```yaml
name: Notify on Community Contribution Label

on:
  pull_request_target:
    types: [labeled]

permissions:
  pull-requests: write

jobs:
  notify:
    if: github.event.label.name == 'community contribution'
    uses: vijilAI/.github/.github/workflows/notify-community-label.yml@main
```
