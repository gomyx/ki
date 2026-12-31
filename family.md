# xokug

xokug is a Python utility that inspects URLs for semicolon report issues and returns a precise exit code.

xokug - semicolon report for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xokug sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
xokug [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
xokug [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
xokug [pass] URL #3: query parameter order is not significant to most servers but
xokug [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xokug [note] URL #5: internationalized domain names are compared in punycode form
xokug [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xokug only handles semicolon report for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
