# pigot

pigot is a Python utility that inspects Dockerfiles for swarm map issues and returns a precise exit code.

pigot - swarm map for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m pigot sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
pigot [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
pigot [note] instruction #2: the latest tag is mutable and breaks reproducible builds
pigot [note] instruction #3: a .dockerignore file controls what reaches the build context
pigot [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
pigot [note] instruction #5: each RUN line creates a layer, so cleanup in a later line do
pigot [pass] instruction #6: build arguments declared before FROM are only visible to FRO
pigot [pass] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pigot only handles swarm map for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
