# wenin

wenin is a TypeScript utility that inspects DNS records for notify stats issues and returns a precise exit code.

wenin - notify stats for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx wenin sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types.

## Sample output

```
wenin [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
wenin [repair] record #2: TXT records longer than 255 bytes are split into several str
wenin [note] record #3: a CNAME cannot coexist with other records at the same name
wenin [note] record #4: trailing dots make a name absolute; without one it may be co
wenin [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
wenin [repair] record #6: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wenin only handles notify stats for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
