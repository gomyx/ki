# xirer

I wrote xirer after the third time hat diff in version strings broke a release; it is one TypeScript file.

xirer - hat diff for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
npx xirer sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
xirer [note] version #1: numeric pre-release identifiers compare numerically, others 
xirer [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
xirer [repair] version #3: a leading v is common in tags but not part of the semver gra
xirer [pass] version #4: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xirer only handles hat diff for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
