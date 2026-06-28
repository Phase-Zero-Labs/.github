# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Email **sregenbaum@tissuedynamics.com** with:

- what you found and where (repo, file, or URL),
- how to reproduce it, and
- the impact as you understand it.

We'll acknowledge receipt and follow up with next steps.

## Secrets

If you discover a leaked credential (API key, token, private key) in any repo,
report it as above and treat it as compromised. Never commit secrets — use the
vault service for shared secrets and `.dev.vars` / environment variables locally.
