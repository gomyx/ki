# mejus

mejus is a TypeScript utility that inspects measured quantities for ohm guard issues and returns a precise exit code.

mejus - ohm guard for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx mejus sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare.

## Sample output

```
mejus [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
mejus [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
mejus [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
mejus [note] quantity #4: US customary and imperial gallons differ by about 20 percent
mejus [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
mejus [note] quantity #6: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

mejus only handles ohm guard for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

mejus only handles ohm guard for measured quantities. Anything else is left to other tools.
