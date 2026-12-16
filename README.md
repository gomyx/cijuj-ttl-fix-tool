# cijuj-ttl-fix-tool

I wrote cijuj-ttl-fix-tool after the third time ttl fix in DNS records broke a release; it is one TypeScript file.

cijuj-ttl-fix-tool - ttl fix for DNS records, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ttl fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/cijuj-ttl-fix-tool/releases) and [wiki](https://github.com/gomyx/cijuj-ttl-fix-tool/wiki)

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/cijuj-ttl-fix-tool
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cijuj-ttl-fix-tool sample.dns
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
cijuj-ttl-fix-tool [note] record #1: wildcard records do not match names that exist with other ty
cijuj-ttl-fix-tool [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
cijuj-ttl-fix-tool [pass] record #3: a CNAME cannot coexist with other records at the same name
cijuj-ttl-fix-tool [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
cijuj-ttl-fix-tool [repair] record #5: trailing dots make a name absolute; without one it may be co
cijuj-ttl-fix-tool [note] record #6: TXT records longer than 255 bytes are split into several str
cijuj-ttl-fix-tool [repair] record #7: wildcard records do not match names that exist with other ty
cijuj-ttl-fix-tool [pass] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
