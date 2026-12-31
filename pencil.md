# muqug

muqug is a TypeScript utility that inspects DNS records for sshfp watch issues and returns a precise exit code.

muqug - sshfp watch for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx muqug sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types.

## Sample output

```
muqug [note] record #1: TXT records longer than 255 bytes are split into several str
muqug [note] record #2: trailing dots make a name absolute; without one it may be co
muqug [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
muqug [pass] record #4: a CNAME cannot coexist with other records at the same name
muqug [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
muqug [note] record #6: wildcard records do not match names that exist with other ty
muqug [repair] record #7: TXT records longer than 255 bytes are split into several str
muqug [pass] record #8: trailing dots make a name absolute; without one it may be co
muqug [pass] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

muqug only handles sshfp watch for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
