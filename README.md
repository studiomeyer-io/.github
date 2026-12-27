# .github

Shared defaults for the repositories of [studiomeyer-io](https://github.com/studiomeyer-io): the organization profile, community files, issue and pull request templates, and reusable workflows.

## Organization Defaults

GitHub uses these files in every repository of the organization that has no file of the same type. A repository overrides a default by adding its own.

| File | Purpose |
|---|---|
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability privately |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask for help |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Setup, pull requests, commit messages |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Contributor Covenant 2.1 |
| [`FUNDING.yml`](FUNDING.yml) | Sponsor button |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Forms for bugs, features and questions |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Pull request template |

Issue templates are all or nothing. As soon as a repository has one valid template or a `config.yml` in its own `.github/ISSUE_TEMPLATE`, none of the forms here appear there.

[`profile/README.md`](profile/README.md) is the public organization profile. A weekly job updates the block between the `org-stats-badges` markers, so leave the markers in place.

## Reusable Workflows

Workflows are not inherited. A repository opts in with a small caller file in its own `.github/workflows/`.

### Issue Triage

[`issue-triage.yml`](.github/workflows/issue-triage.yml) labels a new issue with `needs-triage` and one of `bug`, `enhancement` or `question`, then posts a short acknowledgement. The category comes from the labels of the issue form or from the start of the title. If neither gives a clear answer, only `needs-triage` is set. Possible security reports get a pointer to the security policy instead of a request for details.

```yaml
name: Issue triage

on:
  issues:
    types: [opened]

permissions:
  contents: read
  issues: write

jobs:
  triage:
    uses: studiomeyer-io/.github/.github/workflows/issue-triage.yml@main
    secrets:
      STUDIOMEYER_BOT_PRIVATE_KEY: ${{ secrets.STUDIOMEYER_BOT_PRIVATE_KEY }}
```

### PR Quality Gate

[`pr-quality-gate.yml`](.github/workflows/pr-quality-gate.yml) checks changed JSON and YAML files, `server.json` and `glama.json`, and looks for credentials and internal URLs in added lines. Results appear as annotations and in the job summary. [CONTRIBUTING.md](CONTRIBUTING.md#automated-checks) describes the rules from a contributor's point of view.

```yaml
name: PR quality gate

on:
  pull_request:

permissions:
  contents: read

jobs:
  quality-gate:
    uses: studiomeyer-io/.github/.github/workflows/pr-quality-gate.yml@main
```

Use `pull_request`, never `pull_request_target`. The workflow refuses to run on any other event.

The pattern check catches common mistakes. It does not replace GitHub secret scanning and push protection.

### Permissions

The `permissions` block in the caller is required. The default token in this organization is read-only, and a reusable workflow can lower the permissions it receives but not raise them.

## Bot Identity

Issue triage works without any setup and then comments as `github-actions[bot]`. To use a GitHub App instead, set both of these at organization level and give the calling repositories access:

| Kind | Name | Value |
|---|---|---|
| Variable | `STUDIOMEYER_BOT_APP_ID` | App ID |
| Secret | `STUDIOMEYER_BOT_PRIVATE_KEY` | Private key of the app in PEM format |

The app needs the repository permission **Issues: read and write**. GitHub adds **Metadata: read** by itself. It needs no webhook and must be installed on every repository that uses the workflow.

If the variable or the secret is missing, or no app token can be created, the workflow falls back to `GITHUB_TOKEN` and the run stays green. A failed app token shows up as a warning.

## Changes

Callers follow `@main`, so a merged change to a reusable workflow takes effect in all of them right away. This repository runs both workflows on itself through the two `self-*.yml` callers. Run [actionlint](https://github.com/rhysd/actionlint) before you open a pull request.
