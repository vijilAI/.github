# Contributing to Vijil

Thank you for your interest in contributing to Vijil open-source projects!

## Developer Certificate of Origin (DCO)

All contributions require a Developer Certificate of Origin (DCO) sign-off. By signing off on your commits, you certify that you have the right to submit your work under the repository's open-source license in accordance with the [Developer Certificate of Origin v1.1](https://developercertificate.org/).

### How to sign off commits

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
