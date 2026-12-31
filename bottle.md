# jahen

I wrote jahen after the third time invalid diff in version strings broke a release; it is one TypeScript file.

jahen - invalid diff for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx jahen sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence.

## Sample output

```
jahen [repair] version #1: a leading v is common in tags but not part of the semver gra
jahen [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
jahen [pass] version #3: numeric pre-release identifiers compare numerically, others 
jahen [pass] version #4: leading zeros in numeric fields are invalid
jahen [note] version #5: pre-release versions sort before the release with the same c
jahen [repair] version #6: build metadata after + is ignored for precedence
jahen [pass] version #7: a leading v is common in tags but not part of the semver gra
jahen [note] version #8: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jahen only handles invalid diff for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
