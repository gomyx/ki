# pobul

I wrote pobul after the third time ampersand sort in YAML documents broke a release; it is one TypeScript file.

pobul - ampersand sort for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. Tabs are not allowed for indentation, only spaces. On top of that, a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pobul sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
pobul [repair] document #1: tabs are not allowed for indentation, only spaces
pobul [repair] document #2: a document can hold several streams separated by ---
pobul [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
pobul [pass] document #4: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

pobul only handles ampersand sort for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
