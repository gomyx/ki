# sequr

sequr is a TypeScript utility that inspects YAML documents for ampersand watch issues and returns a precise exit code.

sequr - ampersand watch for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1, while merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sequr sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
sequr [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
sequr [pass] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sequr [pass] document #3: tabs are not allowed for indentation, only spaces
sequr [repair] document #4: a document can hold several streams separated by ---
sequr [pass] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sequr [note] document #6: anchors and aliases can expand exponentially (the billion la
sequr [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
sequr [note] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
