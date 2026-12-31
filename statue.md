# gowil

gowil is a TypeScript utility that inspects DNS records for ttlmax trace issues and returns a precise exit code.

gowil - ttlmax trace for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx gowil sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types.

## Sample output

```
gowil [repair] record #1: TXT records longer than 255 bytes are split into several str
gowil [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
gowil [pass] record #3: trailing dots make a name absolute; without one it may be co
gowil [repair] record #4: a CNAME cannot coexist with other records at the same name
gowil [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
gowil [pass] record #6: wildcard records do not match names that exist with other ty
gowil [pass] record #7: TXT records longer than 255 bytes are split into several str
gowil [repair] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

gowil only handles ttlmax trace for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
