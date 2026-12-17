# wijas-ipv6-lint

wijas-ipv6-lint: point it at your URLs, get a list of ipv6 lint findings, nothing more.

wijas-ipv6-lint - ipv6 lint for URLs, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ipv6 lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/wijas-ipv6-lint/releases) and [wiki](https://github.com/gomyx/wijas-ipv6-lint/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/wijas-ipv6-lint
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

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

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form.

## Sample output

```
wijas-ipv6-lint [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
wijas-ipv6-lint [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wijas-ipv6-lint [repair] URL #3: percent-encoding is case-insensitive in hex digits but many 
wijas-ipv6-lint [repair] URL #4: query parameter order is not significant to most servers but
wijas-ipv6-lint [repair] URL #5: default ports (80, 443) are usually dropped in canonical for
wijas-ipv6-lint [pass] URL #6: internationalized domain names are compared in punycode form
wijas-ipv6-lint [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
wijas-ipv6-lint [pass] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
