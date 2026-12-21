# setup-cli

GitHub Action that installs the [oleander CLI](https://docs.oleander.dev/cli/overview), adds it to `PATH`, and signs in with an API key. Works on Linux and macOS runners.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: OleanderHQ/setup-cli@v1
    with:
      api-key: ${{ secrets.OLEANDER_API_KEY }}
  - run: oleander spark jobs upload jobs/process_sales_data.py
```

Install a specific version without signing in:

```yaml
steps:
  - uses: OleanderHQ/setup-cli@v1
    with:
      version: 0.51.0
```

## Inputs

| Name | Default | Description |
| --- | --- | --- |
| `api-key` | none | API key to sign in with. Leave it out to install the CLI only |
| `version` | latest | Exact CLI version to install |

Create an API key under **Settings** → **Access** → **API keys** in oleander and save it as a repository secret.

## What it does

1. Runs `https://oleander.dev/install.sh` with `OLEANDER_NO_MODIFY_PATH=1`, and `OLEANDER_VERSION` when `version` is set
2. Adds `~/.oleander/bin` to `PATH` for later steps
3. With `api-key`, runs `oleander configure --profile ci` and sets `OLEANDER_PROFILE=ci` for later steps

The action ref and the CLI version are separate: `@v1` picks the action release, `version` picks the CLI.

See [Running in CI](https://docs.oleander.dev/cli/ci) for full workflows.
