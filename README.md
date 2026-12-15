# .github

Account-level community health files for [@zcj-dev](https://github.com/zcj-dev).

GitHub serves the files in this repository as the **default** for every repository under the account
that does not define its own copy. So the issue templates, the pull-request template, the contributing
guide and the security policy below apply to all my public repositories automatically — one place to
maintain instead of twelve.

| File | What it is |
| --- | --- |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | how to report and how to send a pull request |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | contributor covenant v2.1 |
| [`SECURITY.md`](SECURITY.md) | how to report a vulnerability privately, and what is already enforced |
| [`ISSUE_TEMPLATE/bug_report.md`](ISSUE_TEMPLATE/bug_report.md) | bug report form |
| [`ISSUE_TEMPLATE/feature_request.md`](ISSUE_TEMPLATE/feature_request.md) | feature request form |
| [`ISSUE_TEMPLATE/config.yml`](ISSUE_TEMPLATE/config.yml) | template chooser |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | pull request checklist |

## One rule that applies everywhere

**A secret never enters a repository.** Templates carry placeholders (`<YOUR_KEY>`, `<VPS_TAILSCALE_IP>`);
real values live in `.env`, which is git-ignored, and every repository scans its full history before
anything goes public. If you spot a real credential that slipped through, report it privately rather
than opening an issue.
