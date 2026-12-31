# pamor

pamor is a Python utility that inspects Dockerfiles for stdin diff issues and returns a precise exit code.

pamor - stdin diff for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pamor sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, build arguments declared before FROM are only visible to FROM lines.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
pamor [pass] instruction #1: a .dockerignore file controls what reaches the build context
pamor [pass] instruction #2: build arguments declared before FROM are only visible to FRO
pamor [note] instruction #3: ADD auto-extracts local tar archives while COPY does not
pamor [note] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
pamor [note] instruction #5: each RUN line creates a layer, so cleanup in a later line do
pamor [repair] instruction #6: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pamor only handles stdin diff for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
