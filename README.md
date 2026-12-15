# madis

madis validates HTML pages for title length and reports problems in a stable, sortable format.

Title length checks for HTML pages (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/madis/releases)
- [Wiki](https://github.com/tahuq/madis/wiki)

## Setup

```sh
npm install github:tahuq/madis
```

Zero dependencies; requires Node 20 or newer.

## Quick start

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

## The problem

A canonical link only helps when it points to a reachable page. That alone justifies a check. Add the fact that the lang attribute affects hyphenation and screen reader voice.

## Checks

- Relative links resolve against the base element when one is present.
- Browsers repair broken markup differently than strict parsers.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy.

## Example run

```
[FIXABLE] madis page=1 a canonical link only helps when it points to a reachable pa
[FIXABLE] madis page=2 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] madis page=3 relative links resolve against the base element when one is 
[WARN] madis page=4 browsers repair broken markup differently than strict parser
[OK] madis page=5 heading levels are often skipped, which hurts navigation for
[OK] madis page=6 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
