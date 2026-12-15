# madis usage

madis validates HTML pages for title length and reports problems in a stable, sortable format.

```sh
npx madis sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
