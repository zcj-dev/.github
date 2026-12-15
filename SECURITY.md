# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for a security problem. Use GitHub's private reporting flow
instead: on the repository page, go to **Security → Report a vulnerability**
(`https://github.com/zcj-dev/<repo>/security/advisories/new`). If that is unavailable, mail
`jzc181068@gmail.com` with the repository name and a description.

Include, where you can:

- the repository and the version / commit you tested,
- the steps to reproduce,
- the impact you believe it has,
- any suggested fix.

You will get an acknowledgement, and a fix or a written explanation if it is not reproducible or is
by design. Please give a reasonable window before disclosing publicly.

## Scope notes for these repositories

Several projects here talk to **self-hosted, local-first** endpoints (a local model gateway, a LAN
control plane, an OpenAI-compatible API). Things that are *intentionally* out of scope:

- a local endpoint being reachable on `127.0.0.1` / a private Tailscale address,
- bearer tokens that are generated locally and stored only on the machine that uses them,
- example values in `*.example` templates (`<YOUR_KEY>`, `<VPS_TAILSCALE_IP>`, …).

In scope: a real credential committed to history, an authentication bypass in an exposed service,
command injection, path traversal, or a template that ships a working secret instead of a placeholder.

## What is already enforced

- Every repository scans each push and its full history for secrets (gitleaks / a repo-local scanner).
- Templates carry placeholders only; real values stay in `.env`, which is git-ignored.
- Where a service is reachable off-host, it authenticates with a bearer token by default.

If you find a gap in any of the above, that is a valid report.
