# lofiq

I wrote lofiq after the third time precedence summary in version strings broke a release; it is one TypeScript file.

lofiq - precedence summary for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lofiq sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid.

## Sample output

```
lofiq [note] version #1: numeric pre-release identifiers compare numerically, others 
lofiq [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
lofiq [pass] version #3: pre-release versions sort before the release with the same c
lofiq [repair] version #4: build metadata after + is ignored for precedence
lofiq [pass] version #5: a leading v is common in tags but not part of the semver gra
lofiq [pass] version #6: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lofiq only handles precedence summary for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

lofiq only handles precedence summary for version strings. Anything else is left to other tools.
