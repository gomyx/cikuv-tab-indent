# Using cikuv-tab-indent

This usage guide shows how to run cikuv-tab-indent on YAML documents, from a one-off tab indent check to a step in a CI job.

```sh
npx cikuv-tab-indent sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
