# Fluid Attacks SS

Free, open-source action to search for hardcoded secrets on your GitHub repositories.
No account, API key, or registration required to run the scan. Authentication is optional; see [Authentication](#authentication).

## Quick Start (2 minutes)

### 1. Create the GitHub Actions workflow

Add the file `.github/workflows/fa-secrets.yml` to your repository:

```yaml
name: SECRET_SCAN
on:
  push:
  pull_request:
    types: [opened, synchronize, reopened]
  schedule:
    - cron: '0 8 * * 1'  # optional: weekly full scan every Monday at 8am

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          # Only required for differential scanning (scanner_mode: diff).
          # Can be omitted in the default full mode.
          fetch-depth: 0

      - uses: fluidattacks/ss-action@<version>
        id: scan
```

Replace `<version>` with the latest release tag. Without a configuration file, the action scans the entire repository and writes results to `.fluidattacks-ss-results.sarif`.

### 2. (Optional) Add a configuration file

To customize scan paths or output format, create a YAML file anywhere in your repository and pass its path to the action:

```yaml
- uses: fluidattacks/ss-action@<version>
  id: scan
  with:
    scan_config_path: .github/secret-scan-config.yaml
```

See [Configuration](#configuration) for the full list of options.

Commit and push. The scan will run automatically on the next push or pull request.

## Prerequisites

- A GitHub repository (public or private).
- GitHub Actions enabled on the repository.
- A **Linux (x86_64 or aarch64) or macOS (Apple Silicon) runner**. The action installs the `ss` binary; Windows and Intel Mac runners are not supported.
- No account, token, or API key is needed to run the scan. The action is 100% open source. Authentication is optional; see [Authentication](#authentication).

## Authentication

Authenticating attributes the run to your Fluid Attacks group and applies the group's platform policy. Supply credentials in one of two ways.

### OpenID Connect (recommended)

No secret to store. Set the `group` input (required for OIDC) and grant the job `id-token: write`:

```yaml
permissions:
  id-token: write
  contents: read
jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fluidattacks/ss-action@<version>
        with:
          group: my-group
```

In Fluid Attacks, add a trust for issuer `https://token.actions.githubusercontent.com` with the bound claim `repository` = `my-org/my-repo` and enable it for the group. See the [OIDC federation guide](https://docs.fluidattacks.com/find-fix/use-cli/authentication/oidc-federation).

### Group token

```yaml
- uses: fluidattacks/ss-action@<version>
  with:
    api_token: ${{ secrets.FLUID_GROUP_TOKEN }}
```

The token identifies the group by itself, so the `group` input is not needed. It takes precedence over OIDC.

Authentication is best-effort: if `group` is missing or invalid for OIDC or no credentials are available (for example, pull requests from forks get neither `id-token` nor secrets), the action logs a warning and runs the scan unauthenticated.

## How it works

### Default branch detection

The action automatically detects your repository's default branch by running `git remote show origin`. This means it works with any branch name — `main`, `master`, `trunk`, `develop`, or whatever your team uses.

### Scan modes

By default, the action performs a **full scan**: it analyzes the entire repository on every run, regardless of the event or branch.

You can switch to a differential scan with `scanner_mode: diff` — see [Action inputs](#action-inputs). In diff mode:

| Trigger | Scan type | Base for comparison |
|---|---|---|
| Pull request | Differential scan | PR base branch |
| Push to the default branch | Differential scan | Commit before the push (`github.event.before`) |
| Push to any other branch | Differential scan | Default branch |
| Any other event (scheduled, manual, ...) | Full scan | — |

If no base commit is available (for example, the first push of a new branch), the action falls back to a full scan.

### Why `fetch-depth: 0`?

Full scan mode skips all git comparisons, so the default shallow checkout is sufficient.

You only need `fetch-depth: 0` if you set `scanner_mode: diff`: the action needs the full git history to resolve the base commit and to detect your default branch via `git remote show origin`.

## Viewing results

After the workflow runs, results are written to the path configured in `output.file_path`, or to `.fluidattacks-ss-results.sarif` when no configuration file is provided.

### SARIF file

The raw SARIF file is always available in your workspace. You can download it as an artifact, process it with other tools, or upload it to a third-party platform.

### GitHub Security tab (optional)

You can upload the SARIF file to GitHub's Security tab so findings appear as **Code scanning alerts** with inline PR annotations:

```yaml
- name: Upload results to GitHub Security tab
  if: always()
  uses: github/codeql-action/upload-sarif@v4
  with:
    sarif_file: ${{ steps.scan.outputs.sarif_file }}
```

> **Restrictions:** SARIF upload to the Security tab requires **GitHub Advanced Security**, which is available on all public repositories and on private repositories under a GitHub Advanced Security license. On private repositories without that license, the upload step will fail. See [GitHub's documentation](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github) for details.

## Configuration

When `scan_config_path` is provided, the action uses that file exclusively. When omitted, the action runs with built-in defaults: scans the entire repository and writes results to `.fluidattacks-ss-results.sarif`.

Only the `ss`, `output`, `strict` and `strictness_threshold` keys are used by this action.

```yaml
strict: false
strictness_threshold: high   # optional: low, medium, high or critical

ss:
  include:
    - .          # paths to scan
  exclude:
    - tests/     # paths to skip

output:
  file_path: .fluidattacks-ss-results.sarif
  format: SARIF
```

### `ss.include`

A list of paths (files or directories) to scan.

- **Full scan** (default): uses this list, defaulting to `.` (entire repository) if not set.
- **Differential scan** (`scanner_mode: diff`): always uses the list of changed files, regardless of this setting.

### `ss.exclude`

A list of paths to exclude from the scan. Applied in both full and differential modes.

### `strict` and `strictness_threshold`

Control which vulnerabilities set the `vulnerabilities_found` output to `true`. See [Breaking the build](#breaking-the-build) for how they work and how the inputs of the same name interact with them.

### `output`

Controls the results file written to the repository workspace.

| Field | Default | Description |
|---|---|---|
| `file_path` | `.fluidattacks-ss-results.sarif` | Path to the results file |
| `format` | `SARIF` | Output format (`SARIF` or `CSV`) |

## Action inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `scan_config_path` | No | — | Path to the YAML configuration file, relative to the repository root. When omitted, the action runs with built-in defaults. The job fails if the file does not exist at the given path. |
| `scanner_mode` | No | `full` | Scan mode. `full` scans the entire repository (default). `diff` scans only changed files versus the base branch or PR base. |
| `strict` | No | — | `true` or `false`. Sets `vulnerabilities_found` to `true` when vulnerabilities are found. The scan step does not fail by itself. Overrides `strict` in the configuration file. When omitted, the configuration file decides. See [Breaking the build](#breaking-the-build). |
| `strictness_threshold` | No | — | `low`, `medium`, `high` or `critical`. Sets `vulnerabilities_found` to `true` only for vulnerabilities at or above this severity. The scan step does not fail by itself. Overrides `strictness_threshold` in the configuration file. When omitted, the configuration file decides. See [Breaking the build](#breaking-the-build). |
| `group` | No | — | Fluid Attacks group to authenticate as. Required only for OpenID Connect. See [Authentication](#authentication). |
| `api_token` | No | — | Group token, used when OpenID Connect is not an option. Takes precedence over OIDC. See [Authentication](#authentication). |

### `scan_config_path`

Point the action at your configuration file:

```yaml
- uses: fluidattacks/ss-action@<version>
  id: scan
  with:
    scan_config_path: .github/secret-scan-config.yaml
```

The path is relative to the repository root. The job fails immediately if the file does not exist.

### `scanner_mode: diff`

Scans only the files changed relative to the base (see [Scan modes](#scan-modes)). Requires `fetch-depth: 0` in the checkout step so the action can compare git history.

Diff mode is only active on `push` and `pull_request` events. For any other event (e.g. `schedule`, `workflow_dispatch`), the action automatically falls back to a full scan.

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0

- uses: fluidattacks/ss-action@<version>
  id: scan
  with:
    scanner_mode: diff
```

### Breaking the build

The action does **not** fail the scan step when it finds vulnerabilities, with or without `strict` and `strictness_threshold`. The step ends successfully and sets the `vulnerabilities_found` output. This is by design: the same job can post-process the SARIF results and break the build, with no need for a separate scan step.

Two inputs define which vulnerabilities set `vulnerabilities_found` to `true`, and you only need one of them.

Any vulnerability:

```yaml
- uses: fluidattacks/ss-action@<version>
  id: scan
  with:
    strict: true
```

Only vulnerabilities at or above a severity (`low`, `medium`, `high` or `critical`):

```yaml
- uses: fluidattacks/ss-action@<version>
  id: scan
  with:
    strictness_threshold: high
```

`strictness_threshold` works by itself, with or without `strict`. The scan always reports every vulnerability, and `vulnerabilities_found` is `true` only for those that reach the threshold.

To break the build, add a step after the scan that fails the job when that output is `true`:

```yaml
- name: Break the build
  if: steps.scan.outputs.vulnerabilities_found == 'true'
  run: exit 1
```

Place it after the steps that need the results, such as the SARIF upload with `if: always()`.

How the decision is made:

- **Unauthenticated runs:** `strict: true` sets `vulnerabilities_found` to `true` on any vulnerability, and `strictness_threshold` on those at or above that severity.
- **Authenticated runs:** the minimum CVSS score defined in your group's platform policy also applies. When both a policy and `strictness_threshold` are present, the stricter of the two applies, so the workflow can only make the gate stricter than the platform, never looser.
- **Precedence:** the inputs override `strict` and `strictness_threshold` in the configuration file, including `strict: false` over a file that says `true`. When an input is omitted, the file decides.
- **Invalid values:** a value that is not `true`/`false` (for `strict`) or not one of `low`, `medium`, `high`, `critical` (for `strictness_threshold`, lowercase only) is ignored with a warning, so the configuration file decides.

## Action outputs

| Output | Description |
|---|---|
| `skip` | `true` when the scan was skipped because a `diff` run found no changed files, `false` otherwise |
| `sarif_file` | Path to the SARIF results file |
| `vulnerabilities_found` | `true` if any vulnerabilities were detected (at or above the threshold that applies), `false` otherwise |

You can use these outputs in subsequent workflow steps. For example:

```yaml
- name: Comment on PR
  if: steps.scan.outputs.vulnerabilities_found == 'true'
  run: echo "Vulnerabilities were found. Check the Security tab for details."
```

## Common scenarios

### Monorepo: scan only specific folders

```yaml
ss:
  include:
    - services/api/
    - services/web/
  exclude:
    - services/legacy/
```

### Strict mode: block merges with vulnerabilities

Set `strict: true` or `strictness_threshold` (as an action input or in your configuration file) so that `vulnerabilities_found` is `true` for the vulnerabilities that should block the merge. The scan step does not fail by itself, so add a step that fails the job when that output is `true`, and enable **Require status checks to pass before merging** in your repository's branch protection settings:

```yaml
- uses: fluidattacks/ss-action@<version>
  id: scan
  with:
    strictness_threshold: high

- name: Break the build
  if: steps.scan.outputs.vulnerabilities_found == 'true'
  run: exit 1
```

### Export results as CSV

```yaml
output:
  file_path: results.csv
  format: CSV
```

## Troubleshooting

### The scan runs but no results appear in the Security tab

Make sure the "Upload SARIF" step is included in your workflow and uses `if: always()` so it runs even if a later step breaks the build.

### The differential scan analyzes all files instead of just changes

Verify that `fetch-depth: 0` is set in the `actions/checkout` step and that `scanner_mode: diff` is configured. Without full git history, the action cannot determine which files changed.

### The action doesn't detect my default branch

The action runs `git remote show origin` to detect the default branch. This requires `fetch-depth: 0` in the checkout step so the remote metadata is available. If detection fails, verify that the `origin` remote is correctly configured in your repository.

### The pipeline does not fail when there are vulnerabilities

The scan step never fails because of findings, even with `strict: true` or `strictness_threshold`. Add a step that fails when `vulnerabilities_found` is `true`. See [Breaking the build](#breaking-the-build).

### The pipeline fails unexpectedly

Check which step fails. Your own break-the-build step fails the job when `vulnerabilities_found` is `true`. Set `strict: false`, or raise `strictness_threshold`, to change which findings set that output. The action input wins over the configuration file.

### The job fails with "not found in repository"

The path provided to `scan_config_path` does not exist in the repository. Verify the path is correct and relative to the repository root.

## More information

- [Source code on GitHub](https://github.com/fluidattacks/ss-action)
- [Vulnerability database](https://db.fluidattacks.com)
- [Fluid Attacks documentation](https://docs.fluidattacks.com)
- [SARIF format specification](https://sarifweb.azurewebsites.net/)
