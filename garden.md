# kiduh

I wrote kiduh after the third time x509 audit in TLS certificates broke a release; it is one Python file.

kiduh - x509 audit for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
python -m kiduh sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
kiduh [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
kiduh [pass] certificate #2: PEM bundles can hold certificates in any order, but servers 
kiduh [repair] certificate #3: public certificate lifetimes are capped and keep getting sho
kiduh [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
kiduh [note] certificate #5: intermediate certificates must be sent by the server; client
kiduh [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
