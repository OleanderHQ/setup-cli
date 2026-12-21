<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/logo/dark.svg">
  <img src=".github/logo/light.svg" alt="oleander" width="160">
</picture>

# setup-cli

GitHub Action that installs the [oleander](https://oleander.dev) CLI, adds it to `PATH`, and signs in with an API key, so later steps can run any `oleander` command. Works on Linux and macOS runners.

See [Running in CI](https://docs.oleander.dev/cli/ci) in the oleander docs for full workflows.

## Usage

Add an oleander API key as the repository secret `OLEANDER_API_KEY`, then:

```yaml
name: spark
on:
  push:
    branches: [main]
    paths: ["jobs/**"]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: OleanderHQ/setup-cli@v1
        with:
          api-key: ${{ secrets.OLEANDER_API_KEY }}
      - run: oleander spark jobs upload jobs/process_sales_data.py
```

Create the key under **Settings** → **Access** → **[API keys](https://oleander.dev/app/settings/config/api-keys)**.

To install a specific version without signing in:

```yaml
- uses: OleanderHQ/setup-cli@v1
  with:
    version: 0.51.0
```

## Inputs

| Name | Default | Description |
| --- | --- | --- |
| `api-key` | none | API key to sign in with. Leave it out to install the CLI only |
| `version` | latest | Exact CLI version to install |

## What it does

1. Runs `https://oleander.dev/install.sh` with `OLEANDER_NO_MODIFY_PATH=1`, and `OLEANDER_VERSION` when `version` is set.
2. Adds `~/.oleander/bin` to `PATH` for later steps.
3. With `api-key`, runs `oleander configure --profile ci` and sets `OLEANDER_PROFILE=ci` for later steps.

The action ref and the CLI version are separate: `@v1` picks the action release, `version` picks the CLI.

Windows runners aren't supported yet.
