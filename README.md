# rate-limit-planner

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check rate-limit-planner`. This repository is archived.

Review API workload notes for missing rate limits, retries, and backoff.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `unbounded-concurrency` | high | Concurrency is unbounded | Set max concurrency and queue behavior |
| `retry-forever` | medium | Retry policy is unbounded | Use bounded retries with jitter |
| `missing-backoff` | low | Backoff is missing | Add exponential backoff and retry-after handling |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/rate-limit-planner.git
cd rate-limit-planner
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
send 10000 requests concurrency: unlimited retry forever no backoff
```

```bash
rate-limit-planner examples/sample.txt
```

```text
# rate-limit-planner report

Risk level: **high**
Risk score: `9`
Records scanned: `1`

## Findings

- **high** `unbounded-concurrency` in `line:1`: concurrency is unbounded
  Recommendation: Set max concurrency and queue behavior.
- **medium** `retry-forever` in `line:1`: retry policy is unbounded
  Recommendation: Use bounded retries with jitter.
- **low** `missing-backoff` in `line:1`: backoff is missing
  Recommendation: Add exponential backoff and retry-after handling.
```

A record that passes every check looks like this:

```text
send 1000 requests concurrency 5 retry 3 exponential backoff rate_limit 60/min
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/rate_limit_planner/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
