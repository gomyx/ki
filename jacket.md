# buzir

I wrote buzir after the third time patchlevel report in version strings broke a release; it is one TypeScript file.

buzir - patchlevel report for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx buzir sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
buzir [pass] version #1: pre-release versions sort before the release with the same c
buzir [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
buzir [note] version #3: leading zeros in numeric fields are invalid
buzir [note] version #4: numeric pre-release identifiers compare numerically, others 
buzir [repair] version #5: build metadata after + is ignored for precedence
buzir [pass] version #6: a leading v is common in tags but not part of the semver gra
buzir [pass] version #7: pre-release versions sort before the release with the same c
buzir [repair] version #8: caret ranges treat 0.x versions differently from 1.x and abo
buzir [repair] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

buzir only handles patchlevel report for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
