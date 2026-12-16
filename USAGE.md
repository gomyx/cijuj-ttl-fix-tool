# Using cijuj-ttl-fix-tool

This usage guide shows how to run cijuj-ttl-fix-tool on DNS records, from a one-off ttl fix check to a step in a CI job.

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
