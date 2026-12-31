# xufom

I wrote xufom after the third time defport fix in URLs broke a release; it is one Python file.

xufom - defport fix for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xufom sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
xufom [note] URL #1: default ports (80, 443) are usually dropped in canonical for
xufom [pass] URL #2: percent-encoding is case-insensitive in hex digits but many 
xufom [note] URL #3: internationalized domain names are compared in punycode form
xufom [note] URL #4: query parameter order is not significant to most servers but
xufom [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xufom [repair] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
xufom [note] URL #7: default ports (80, 443) are usually dropped in canonical for
xufom [pass] URL #8: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
