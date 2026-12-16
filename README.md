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

### Community Contribution Auto-Label & Notification (`.github/workflows/notify-community-label.yml`)

Automatically applies the `community contribution` label (and `1st time contributor` when GitHub reports `FIRST_TIME_CONTRIBUTOR` or `FIRST_TIMER`) to PRs opened by contributors outside `vijilAI`, creating any missing labels automatically, and mentions a maintainer (`@rpaik-vijil` by default) in a PR comment — both on auto-labeled PRs and whenever `community contribution` is added manually. Uses `pull_request_target` with no code checkout so it works safely on fork PRs.

To enable it in any `vijilAI` repository, add `.github/workflows/notify-community-label.yml`:

```yaml
name: Community Contribution Label & Notify

on:
  pull_request_target:
    types: [opened, labeled]

permissions:
  issues: write
  pull-requests: write

jobs:
  community-pr:
    if: >
      (github.event.action == 'opened' &&
       github.event.pull_request.author_association != 'MEMBER' &&
       github.event.pull_request.author_association != 'OWNER' &&
       github.event.pull_request.user.type != 'Bot') ||
      (github.event.action == 'labeled' &&
       github.event.label.name == 'community contribution')
    uses: vijilAI/.github/.github/workflows/notify-community-label.yml@main
```
