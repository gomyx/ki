# melic

melic is a TypeScript utility that inspects DNS records for rdata map issues and returns a precise exit code.

melic - rdata map for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx melic sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, TXT records longer than 255 bytes are split into several strings.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name.

## Sample output

```
melic [pass] record #1: wildcard records do not match names that exist with other ty
melic [pass] record #2: TXT records longer than 255 bytes are split into several str
melic [repair] record #3: SPF allows at most 10 DNS lookups during evaluation
melic [note] record #4: TTLs are cached by resolvers, so lowering one takes effect o
melic [repair] record #5: trailing dots make a name absolute; without one it may be co
melic [repair] record #6: a CNAME cannot coexist with other records at the same name
melic [note] record #7: wildcard records do not match names that exist with other ty
melic [note] record #8: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
