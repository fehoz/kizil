# kizil

kizil checks environment files for key casing problems and prints a short, stable report you can diff in CI.

kizil: compact env utility for key casing (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about key casing
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/kizil/releases) and [wiki](https://github.com/fehoz/kizil/wiki)

## Why

The tool exists because duplicate keys silently override earlier ones. A related trap is that variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/kizil
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx kizil input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping.

## Example report

```
kizil: variable 1: fix - duplicate keys silently override earlier ones
kizil: variable 2: warn - variable expansion like ${VAR} is loader-specific
kizil: variable 3: ok - multi-line values need quotes and are often mishandled
kizil: variable 4: warn - secrets end up in .env files that get committed
kizil: variable 5: fix - export prefixes are accepted by some loaders and not others
kizil: variable 6: warn - .env files have no single standard for quoting or escaping
kizil: variable 7: warn - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
