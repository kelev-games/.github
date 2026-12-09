# kelev-games/.github

Org-wide defaults for kelev-games repositories.

- `.github/pull_request_template.md`: default PR template for repositories that don't have their own.
- `.github/workflows/pr-visual-evidence.yml`: required on every repository's default branch by the org ruleset `pr-visual-evidence`. See `docs/PR_VISUAL_EVIDENCE.md` in kelev-games-infrastructure.

This repository is public so the required workflow can run on public repositories. It must never contain secrets.

Changes to this repository go through pull requests like every other kelev-games repository; the org ruleset blocks direct pushes to `main`.
