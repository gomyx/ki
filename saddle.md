# hukod

hukod is a Python utility that inspects TLS certificates for tls13 watch issues and returns a precise exit code.

hukod - tls13 watch for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: clock skew on a client makes a fresh certificate look not-yet-valid, while public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m hukod sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
hukod [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
hukod [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
hukod [repair] certificate #3: intermediate certificates must be sent by the server; client
hukod [pass] certificate #4: the subject CN is ignored by modern clients when a SAN exten
hukod [note] certificate #5: wildcards cover exactly one label, not sub-subdomains
hukod [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
hukod [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
hukod [pass] certificate #8: public certificate lifetimes are capped and keep getting sho
hukod [note] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
