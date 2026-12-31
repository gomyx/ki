# cetit

I wrote cetit after the third time readonly fix in Dockerfiles broke a release; it is one Python file.

cetit - readonly fix for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cetit sample.docker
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
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, ADD auto-extracts local tar archives while COPY does not.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context.

## Sample output

```
cetit [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
cetit [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
cetit [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
cetit [pass] instruction #4: the latest tag is mutable and breaks reproducible builds
cetit [repair] instruction #5: build arguments declared before FROM are only visible to FRO
cetit [note] instruction #6: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
