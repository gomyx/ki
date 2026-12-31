# kaqih

kaqih is a Python utility that inspects TLS certificates for ecdsa stats issues and returns a precise exit code.

kaqih - ecdsa stats for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kaqih sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

The short version: the subject CN is ignored by modern clients when a SAN extension is present. Also, public certificate lifetimes are capped and keep getting shorter.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
kaqih [pass] certificate #1: the subject CN is ignored by modern clients when a SAN exten
kaqih [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
kaqih [note] certificate #3: intermediate certificates must be sent by the server; client
kaqih [note] certificate #4: PEM bundles can hold certificates in any order, but servers 
kaqih [note] certificate #5: wildcards cover exactly one label, not sub-subdomains
kaqih [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
kaqih [note] certificate #7: the subject CN is ignored by modern clients when a SAN exten
kaqih [note] certificate #8: public certificate lifetimes are capped and keep getting sho
kaqih [repair] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
