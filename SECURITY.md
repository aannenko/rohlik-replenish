# Security policy

## Reporting a vulnerability

Report security problems privately, with **Report a vulnerability** on the
[Security tab](https://github.com/aannenko/rohlik-replenish/security/advisories/new), not in a public issue. Reports
are answered on a best-effort basis.

Never put personal data in a report or an issue: no database (`replenish.db`), setup report, `auth.json`, keyring
entries, tokens, order history or addresses. Describe the problem instead, or reproduce it on the made-up household
in `skills/rohlik-replenish/tests/synthetic.py`.

## Scope

In scope: this repository's code and packaging. For example:

- the engine calling a Rohlik tool outside its allowlist, or writing to the cart in a dry run;
- tokens or personal data leaking into files, logs, the repository or the agent's output;
- the plugin or CI running code it shouldn't.

Out of scope: Rohlik's own services, including its MCP server and login. Report those to Rohlik.

## Supported versions

Only the latest release.
