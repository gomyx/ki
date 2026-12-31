# jiwig

I wrote jiwig after the third time tracking count in URLs broke a release; it is one Python file.

jiwig - tracking count for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
python -m jiwig sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
jiwig [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
jiwig [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
jiwig [repair] URL #3: internationalized domain names are compared in punycode form
jiwig [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
jiwig [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jiwig [pass] URL #6: query parameter order is not significant to most servers but
jiwig [note] URL #7: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
