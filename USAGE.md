# Using wijas-ipv6-lint

This usage guide shows how to run wijas-ipv6-lint on URLs, from a one-off ipv6 lint check to a step in a CI job.

```sh
python -m wijas-ipv6-lint sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
