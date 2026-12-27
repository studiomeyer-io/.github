# Contributing

Issues and pull requests welcome.

This guide applies to every repository in this organization that does not have its own `CONTRIBUTING.md`. If a project's README describes a different setup, follow the README.

## Before You Start

Small fixes can go straight into a pull request. For anything larger, open an issue first so we can agree on the approach before you spend time on it.

## Getting Started

```bash
git clone <repo-url>
cd <repo>
npm install
npm test
npm run build
```

Projects in other languages list their commands in the README. For Rust, that is usually `cargo test` and `cargo build`.

## Pull Requests

- One feature or fix per PR
- Include tests when applicable
- Run `npm test` and `npm run build` before submitting
- Keep PRs small and focused
- Update the documentation when behavior changes
- Use made-up data in tests and examples, never real credentials or customer data

## Automated Checks

Some repositories run our shared [PR quality gate](.github/workflows/pr-quality-gate.yml). It needs no secrets, so it also runs on pull requests from forks.

It fails on broken JSON or YAML in changed files, on an invalid `server.json` or `glama.json`, and on credentials or internal URLs in added lines. It scans every commit in the pull request, so deleting a key in a later commit is not enough. Revoke the key first, then rewrite your branch.

Placeholders such as `ghp_xxxxxxxxxxxx` or `sk-your-key` pass. If an internal URL is part of an example, put `quality-gate: allow-internal-url` in a comment on the same line.

## Commit Messages

Format: `type: short description`

Types: `feat`, `fix`, `docs`, `chore`, `test`

```text
fix: handle empty search results
docs: explain the OAuth setup
```

## License

By contributing, you agree that your work is released under the license of the repository you contribute to.

## Security

Do not report vulnerabilities in public. See [SECURITY.md](SECURITY.md).

## Questions?

Open an issue or reach out at hello@studiomeyer.io. [SUPPORT.md](SUPPORT.md) has the details.
