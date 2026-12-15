# Contributing

Thanks for taking the time to look at one of my projects. Issues and pull requests are welcome on
any repository under [@zcj-dev](https://github.com/zcj-dev).

## Before you open an issue

- **Search first.** Many of these are small, single-purpose tools; the answer may already be in an
  existing issue or in the README's "Design notes".
- **One issue per problem.** Include the repository name, your OS, the exact command you ran, what
  you expected and what actually happened. Paste the full error output, not a summary of it.
- **Never paste a real secret.** Redact API keys, tokens, cookies and IP addresses. Replace them
  with `<REDACTED>`.

## Pull requests

1. Fork the repository and branch off `main` (e.g. `fix/timeout-retry`).
2. Keep the change focused: one concern per pull request. Unrelated refactors belong in their own PR.
3. Read the surrounding code before changing it, and run the repository's checks locally:
   - Python projects: `python -m unittest discover -s tests -p "test_*.py" -v`
   - Node projects: `npm test`
   - Anything touching secrets: the repo's `.gitleaks.toml` / `scripts/scan_secrets.py` gate must pass.
4. Write commit messages in the imperative mood and prefix them (`feat:`, `fix:`, `docs:`, `test:`,
   `chore:`).
5. Open the PR with a short description of **why** the change is needed and **how** you verified it.
   A change without a verification step is not done.

## Style

- Match the existing file: tabs vs spaces, quoting, comment language. Do not reformat files you
  are not otherwise touching.
- New behaviour gets a test that fails before the change and passes after it. If it genuinely cannot
  be tested offline, say so in the PR description instead of skipping silently.
- Keep dependencies at zero where the project already has zero. A one-file script beats a framework.

## Review

I read every PR. If it sits for a while, a polite ping is fine. Once merged, your commit stays in the
history as-is; a `.mailmap` unifies identities, so tell me the name/email you want mapped if you use
several.
