# ee-action

Reusable GitHub Actions for the [ee CLI](https://github.com/n1rna/ee-cli) — manage environment variables with schema-based validation.

This repo provides three actions:

| Action | Usage | Description |
|--------|-------|-------------|
| **Hydrate** | `n1rna/ee-action/hydrate@v1` | Generate env files from GitHub secrets + schema defaults |
| **Push** | `n1rna/ee-action/push@v1` | Push one environment's secrets to GitHub or Cloudflare |
| **Sync** | `n1rna/ee-action/sync@v1` | Push **every** project/environment in a secrets repo to its origins |

Every action is a named subfolder, addressed as `n1rna/ee-action/<action>@v1`.

> **Migration (breaking):** the hydrate action moved from the repo root to
> `hydrate/`. Update `uses: n1rna/ee-action@v1` → `uses: n1rna/ee-action/hydrate@v1`.
> The bare `n1rna/ee-action@…` reference no longer resolves to an action.

---

## Hydrate (`n1rna/ee-action/hydrate@v1`)

Generate environment files from a bundled GitHub secret using `ee hydrate`.

### Usage

```yaml
- name: Prepare environment
  uses: n1rna/ee-action/hydrate@v1
  with:
    environment: production
    config_path: .ee
    env_file: .env.production
    gh_secret: ${{ secrets.ENV_PRODUCTION }}
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `environment` | Yes | | Target environment name passed to `ee hydrate` |
| `config_path` | Yes | | Path to the `.ee` config file |
| `env_file` | Yes | | Output file path for the generated env file |
| `gh_secret` | Yes | | Multi-line `KEY=VALUE` string from a GitHub secret |
| `format` | No | `dotenv` | Output format (`dotenv`, `json`, `yaml`) |
| `ee_version` | No | `latest` | ee CLI version to download from releases |

### How it works

1. **Installs the ee CLI** from GitHub releases (auto-detects OS and architecture)
2. **Writes `gh_secret`** to a temp file and applies it as environment variables
3. **Runs `ee hydrate`** to resolve schema variables from the applied env vars, falling back to schema defaults

---

## Push (`n1rna/ee-action/push@v1`)

Push environment secrets from `.env` files to GitHub Actions secrets or Cloudflare Workers.

This is useful when you have a repository dedicated to managing `.env` files and want to sync them to remote targets automatically.

### Usage — Push to GitHub

```yaml
- name: Push secrets to GitHub
  uses: n1rna/ee-action/push@v1
  with:
    environment: production
    config_path: .ee
    origin: github
    gh_token: ${{ secrets.GH_PAT }}
```

> **Note:** `GITHUB_TOKEN` cannot create/update secrets in other repos. Use a Personal Access Token (PAT) with `repo` scope, or a fine-grained token with "Secrets" read/write permission.

### Usage — Push to Cloudflare Workers

```yaml
- name: Push secrets to Cloudflare
  uses: n1rna/ee-action/push@v1
  with:
    environment: production
    config_path: .ee
    origin: cloudflare
    cloudflare_api_token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `environment` | Yes | | Target environment name to push |
| `config_path` | No | `.ee` | Path to the `.ee` config file |
| `origin` | No | *(auto)* | Origin name (auto-resolved if only one configured) |
| `mode` | No | *(from config)* | Override push mode (`bundled` or `individual`) |
| `dry_run` | No | `false` | Preview what would be pushed without executing |
| `gh_token` | No | | GitHub token for `gh` CLI (required for GitHub origins) |
| `cloudflare_api_token` | No | | Cloudflare API token for `wrangler` (required for Cloudflare origins) |
| `ee_version` | No | `latest` | ee CLI version to download from releases |

### How it works

1. **Installs the ee CLI** from GitHub releases (auto-detects OS and architecture)
2. **Installs wrangler** if a Cloudflare API token is provided and wrangler is not already available
3. **Runs `ee push`** with the configured origin, environment, and mode — reading `.env` files from the repo and pushing to the remote target

---

## Sync (`n1rna/ee-action/sync@v1`)

Push **an entire secrets repository** to its origins in one step. Where `push`
handles a single environment, `sync` discovers every project and fans out over
all of their origins — this is the action for a dedicated "secrets vault" repo.

### Recommended repo layout

```
projects/
  api/
    .ee              # project + environments + origins  (no schema, no values)
    regtest.env      # the actual KEY=VALUE values
    signet.env
    testnet.env
  web/
    .ee
    development.env
```

One folder per project, each with its own `.ee`. `sync` iterates
`projects/*/.ee`, and for every origin runs `ee push <origin> <environment>` from
inside that project's folder.

### Picking the environment per origin

`ee push` needs both an origin **and** an environment. `sync` resolves the
environment for each origin in this order:

1. an explicit **`sync_env`** field on the origin (recommended — decouples "which
   values to read" from "where to write"),
2. the origin's `environment` field, then
3. the origin key with a `github_` / `cloudflare_` prefix stripped
   (so an origin keyed `github_regtest` implies environment `regtest`).

```jsonc
// projects/api/.ee
{
  "project": "sigvault-api",
  "environments": {
    "regtest": { "sheets": ["regtest.env"] }
  },
  "origins": {
    "github_regtest": {
      "type": "github", "mode": "bundled",
      "secret_name": "ENV_VARS_API", "repo": "myorg/app",
      "environment": "regtest", "sync_env": "regtest"
    }
  }
}
```

`sync_env` is a plain hint — `ee` ignores unknown fields, so it never affects the
push itself.

### Usage

```yaml
- name: Sync all secrets
  uses: n1rna/ee-action/sync@v1
  with:
    gh_token: ${{ secrets.GH_PAT }}
    # cloudflare_api_token: ${{ secrets.CLOUDFLARE_API_TOKEN }}   # if any CF origins
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `projects_dir` | No | `projects` | Directory of per-project subfolders, each with a `.ee` |
| `project` | No | *(all)* | Only sync this one project subfolder |
| `dry_run` | No | `false` | Resolve and print targets without pushing |
| `gh_token` | No | | GitHub token for `gh` (required for GitHub origins) |
| `cloudflare_api_token` | No | | Cloudflare API token for `wrangler` (required for Cloudflare origins) |
| `ee_version` | No | `latest` | ee CLI version to download from releases |

### Outputs

| Output | Description |
|--------|-------------|
| `pushed` | Number of `(project, origin, environment)` targets pushed successfully |
| `failed` | Number of targets that failed (the step also exits non-zero) |

> **Note:** `GITHUB_TOKEN` cannot write secrets to another repo. Use a PAT or App
> token with **Secrets + Environments** read/write on the target repo. For
> environment-scoped secrets, the target environments must already exist there.

---

## End-to-End Example

A dedicated secrets-vault repo that syncs everything to its origins on every push
to `main`:

```yaml
# .github/workflows/sync-secrets.yml
name: Sync secrets to origins
on:
  push:
    branches: [main]
    paths: ['projects/**']
  workflow_dispatch:
    inputs:
      dry_run:
        type: boolean
        default: false

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: n1rna/ee-action/sync@v1
        with:
          gh_token: ${{ secrets.GH_PAT }}
          dry_run: ${{ inputs.dry_run }}
```

Prefer to wire projects up one at a time? Use `push` per target instead:

```yaml
      - uses: n1rna/ee-action/push@v1
        with:
          config_path: .ee.api
          environment: production
          origin: github
          gh_token: ${{ secrets.GH_PAT }}
```

And in a consuming repo, hydrate the secrets at deploy time:

```yaml
# .github/workflows/deploy.yml
steps:
  - uses: actions/checkout@v4

  - name: Prepare environment
    uses: n1rna/ee-action/hydrate@v1
    with:
      environment: production
      config_path: .ee
      env_file: .env.production
      gh_secret: ${{ secrets.ENV_PRODUCTION }}

  - run: docker build --env-file .env.production -t myapp .
```
