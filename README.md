<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/logo/dark.svg">
  <img src=".github/logo/light.svg" alt="oleander" width="160">
</picture>

# Setup CLI Action

GitHub Action that installs the [oleander](https://oleander.dev) CLI, and adds it to `PATH`, so later steps can run any `oleander` command. Works on Linux, macOS, and Windows runners.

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
      - name: Upload
        env:
          OLEANDER_API_KEY: ${{ secrets.OLEANDER_API_KEY }}
        run: oleander spark jobs upload jobs/process_sales_data.py
```

The CLI reads `OLEANDER_API_KEY` directly, so there's no sign-in step. Pass the secret only to the steps that need it. To give it to every later step instead, set `api-key`:

```yaml
- uses: OleanderHQ/setup-cli@v1
  with:
    api-key: ${{ secrets.OLEANDER_API_KEY }}
```

Create the key under **Settings** → **Access** → **[API keys](https://oleander.dev/app/settings/config/api-keys)**.

To install a specific version:

```yaml
- uses: OleanderHQ/setup-cli@v1
  with:
    version: 1.0.0
```

## Inputs

| Name | Default | Description |
| --- | --- | --- |
| `api-key` | none | Set `OLEANDER_API_KEY` for every later step. Leave it out to pass the key per step |
| `version` | latest | Exact CLI version to install |

## What it does

1. Runs `https://oleander.dev/install` (`install.ps1` on Windows) with `OLEANDER_NO_MODIFY_PATH=1`, and `OLEANDER_VERSION` when `version` is set.
2. Adds `~/.oleander/bin` to `PATH` for later steps.
3. With `api-key`, masks the key and sets `OLEANDER_API_KEY` for later steps.

The action ref and the CLI version are separate: `@v1` picks the action release, `version` picks the CLI.
