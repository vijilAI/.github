# Contributing to Vijil

Thank you for your interest in contributing to Vijil open-source projects!

## Code of Conduct

Everyone contributing to Vijil is expected to abide by our [Community Code of Conduct](https://github.com/vijilAI/.github/blob/main/CODE_OF_CONDUCT.md). If you have any concerns or questions, please email conduct@vijil.ai.

## Developer Certificate of Origin (DCO)

All contributions require a Developer Certificate of Origin (DCO) sign-off. By signing off on your commits, you certify that you have the right to submit your work under the repository's open-source license in accordance with the [Developer Certificate of Origin v1.1](https://developercertificate.org/).

### How to sign off commits

#### Git CLI
Add the `-s` (or `--signoff`) flag whenever you commit:

```bash
git commit -s -m "feat: describe your change"
```

This appends a trailer to your commit message using your configured Git name and email:

```text
Signed-off-by: Your Name <you@example.com>
```

Make sure your Git identity is configured first:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

#### GitHub Web UI
- When **web-based commit sign-offs** are enabled on the repository or organization, GitHub automatically appends `Signed-off-by:` to commits made through the browser (file edits, new files, and applied PR suggestions).
- If the Commit changes dialog does not show an automatic sign-off notice, add `Signed-off-by: Your Name <you@example.com>` on its own line in the **Extended description** box before committing.
- *Note:* GitHub's web UI cannot retroactively sign off commits already pushed to a pull request branch—use the CLI commands below to fix those.

#### VS Code / Cursor
Enable automatic sign-offs for all commits made through the Source Control panel by adding this to your user `settings.json`:

```json
{
  "git.alwaysSignOff": true
}
```

#### JetBrains IDEs (PyCharm, IntelliJ, GoLand, etc.)
In the **Commit** tool window, click the gear icon (**Commit Options**) and enable **Sign-off commit**.

### Fixing commits missing a sign-off

If the DCO check fails on your pull request:

- **For the most recent commit only:**
  ```bash
  git commit --amend --no-edit -s
  git push --force-with-lease
  ```
- **For multiple commits on your branch:**
  ```bash
  git rebase --signoff origin/main
  git push --force-with-lease
  ```

## Pull Requests

1. Fork the repository and create a feature branch from `main`.
2. Keep changes focused and include tests where appropriate.
3. Ensure all commits are signed off (`git commit -s`) and CI checks pass.
4. Open a pull request describing the motivation and summary of your changes.

## Security Vulnerability Report

Please visit our [Security Policy page](https://github.com/vijilAI/.github/blob/main/SECURITY.md) for reporting security vulnerability for Vijil's open-source software.
