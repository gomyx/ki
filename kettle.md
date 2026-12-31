# moveb

I wrote moveb after the third time stub guard in DNS records broke a release; it is one TypeScript file.

moveb - stub guard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
npx moveb sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
moveb [pass] record #1: wildcard records do not match names that exist with other ty
moveb [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
moveb [pass] record #3: a CNAME cannot coexist with other records at the same name
moveb [repair] record #4: trailing dots make a name absolute; without one it may be co
moveb [repair] record #5: TXT records longer than 255 bytes are split into several str
moveb [repair] record #6: SPF allows at most 10 DNS lookups during evaluation
moveb [note] record #7: wildcard records do not match names that exist with other ty
moveb [pass] record #8: TTLs are cached by resolvers, so lowering one takes effect o
moveb [note] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
