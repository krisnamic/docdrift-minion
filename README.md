# docdrift-minion

docdrift checks OpenMinion's documentation against the `openminion` package you
have installed. It reads Markdown and Python files, extracts each
`from openminion ... import ...` line and each CLI command in a fenced block,
and tests them against the package. An agent pass built on the OpenMinion 0.1
Python SDK covers claims a script cannot see: keyword arguments, and names or
commands mentioned in prose.

Built for Cortensor Hackathon #5.

## Status

- The scan works without a model or an API key.
- The agent pass has run against a scripted provider in the test suite. I have
  not run it with a real model yet, so treat it as unproven.

## Results

Checked against `openminion==0.1.25`:

| Docs | Files | Checks | Missing | Exit | Report |
|---|---|---|---|---|---|
| `v0.1.25` README, `docs/`, `examples/` | 105 | 237 | 0 | 0 | [reports/current.md](reports/current.md) |
| `v0.0.2` README, `docs/`, `examples/` | 55 | 27 | 6 | 1 | [reports/v0.0.2.md](reports/v0.0.2.md) |

The current docs match the package. The `v0.0.2` docs fail on a removed
`dashboard` command and five imports from `openminion.extensions.base` and
`openminion.providers.base`, two modules that 0.1.25 no longer ships.

## Run the scan

You need Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/krisnamic/docdrift-minion && cd docdrift-minion
uv sync
git clone --depth 1 --branch v0.1.25 https://github.com/openminion/openminion.git ../openminion-src
uv run python docdrift.py --no-model \
  --docs ../openminion-src/README.md \
  --docs ../openminion-src/docs \
  --docs ../openminion-src/examples \
  --out reports/current.md
```

The scan takes about three minutes. Each `--help` call costs 0.6 seconds and
docdrift prints nothing until it finishes.

Exit status:

- `0`: docdrift checked everything and found nothing wrong.
- `1`: one or more checks came back `MISSING` or `BROKEN`.
- `2`: usage error, no files matched, or the run stopped early. The report's
  first line says `INCOMPLETE`.

## Run the agent pass

Create an OpenMinion config with `openminion setup` for a provider that
supports tool calling, then drop `--no-model`:

```bash
uv run python docdrift.py --docs ../openminion-src/docs --config .openminion/agents.json
```

`--agent-id` selects a profile when the config holds several. I will replace
this section with exact, tested commands after the first real run.

## How it uses the SDK

- `check_import`, `check_signature` and `check_cli` carry
  `@tool(min_scope="READ_ONLY", idempotent=True)`, so OpenMinion runs them
  without asking.
- `write_patch` is a bare `@tool`. OpenMinion pauses for approval and docdrift
  asks you `y/N` in the terminal. Without a terminal, docdrift does not offer
  the tool to the model.
- One `Agent` serves the run. Each file gets its own `session_id`, and each
  chunk of up to 8,000 characters gets one `agent.run()`.
- Each tool call appends a record to a ledger, and docdrift writes the report
  from that ledger. A verdict cannot appear without a check behind it.
- A turn that raises `TurnTimeoutError` or `ProviderError` marks its chunk as
  failed. The run continues and exits `2`.

## What the checks do

- `check_import` resolves a dotted path inside `openminion` and refuses
  anything outside it.
- `check_signature` compares documented keyword arguments with
  `inspect.signature`.
- `check_cli` runs `<console script> [subcommand words] --help` and nothing
  else. It does not execute the documented command. A flag passes when the
  help text declares it in the usage line or at the start of an option row.

## Limits

- docdrift skips short flags and flag values.
- The scan does not see commands after `&&`, `;` or a pipe, commands behind
  `sudo` or `uvx`, a path-qualified interpreter such as
  `.venv/bin/python -m openminion`, or fences inside blockquotes.
- A flag declared on a parent command reports `MISSING` on the child.
- An unwritable `--out` path exits `1` with a traceback.

## Tests

```bash
uv run pytest -q
```

26 tests. One of them drives real tool calls offline by replacing the echo
provider's `complete` method, and it depends on a private SDK class.

## Findings

[FINDINGS.md](FINDINGS.md) logs each SDK surprise I hit while building this,
with a repro for each.

## License

MIT
