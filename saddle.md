# kaciq

I wrote kaciq after the third time lame score in DNS records broke a release; it is one TypeScript file.

kaciq - lame score for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: TXT records longer than 255 bytes are split into several strings, while TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx kaciq sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
kaciq [pass] record #1: TXT records longer than 255 bytes are split into several str
kaciq [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
kaciq [repair] record #3: wildcard records do not match names that exist with other ty
kaciq [pass] record #4: trailing dots make a name absolute; without one it may be co
kaciq [note] record #5: a CNAME cannot coexist with other records at the same name
kaciq [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
kaciq [repair] record #7: TXT records longer than 255 bytes are split into several str
kaciq [note] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kaciq only handles lame score for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
