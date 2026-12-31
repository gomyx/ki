# rajun

rajun is a TypeScript utility that inspects version strings for backport watch issues and returns a precise exit code.

rajun - backport watch for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while leading zeros in numeric fields are invalid.

## Running it

```sh
npx rajun sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
rajun [note] version #1: numeric pre-release identifiers compare numerically, others 
rajun [pass] version #2: leading zeros in numeric fields are invalid
rajun [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
rajun [note] version #4: a leading v is common in tags but not part of the semver gra
rajun [repair] version #5: build metadata after + is ignored for precedence
rajun [pass] version #6: pre-release versions sort before the release with the same c
rajun [repair] version #7: numeric pre-release identifiers compare numerically, others 
rajun [pass] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

rajun only handles backport watch for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
