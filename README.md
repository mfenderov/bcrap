# bcrap

CRAP scores for [Blood](https://github.com/anomalyco/blood) functions, written in Blood.

`bcrap` scans `.blood` source files, computes cyclomatic complexity per `fn`, and combines it
with test reachability to rank risky functions.

The CRAP score of a function is:

```
complexity² × (1 − coverage/100)³ + complexity
```

At 100% coverage a function scores its complexity; an uncovered function of complexity 10
scores 110.

## Coverage

Blood has no coverage-profile output (nothing like a line coverage file). `bcrap` uses Blood's
own test reachability instead: for every function symbol it asks the Blood toolchain

```sh
blood test --list <symbol>
```

and treats the function as covered (`100.0%`) when at least one test reaches it, uncovered
(`0.0%`) otherwise. This is binary reach coverage, not statement coverage — it answers "does any
test reach this function?", which is exactly the signal Blood itself uses to skip unaffected
tests.

Because of that, `--reach` is required, and the command runs in the current directory: run
`bcrap` from the Blood project root with `blood` on `PATH`.

## Build

Requires [Blood](https://github.com/anomalyco/blood) (tested with v0.0.26) and Clang 16+.

```sh
blood build bcrap.main -o bcrap
```

Or run from source:

```sh
blood run -- --reach -version
```

## Usage

```sh
bcrap --reach ./...
bcrap --reach -max 12 ./...
bcrap --reach -max 12 -v ./...
bcrap --reach -json ./...
bcrap --reach -exclude '*_tests.blood' ./...
```

```
       CRAP     Complexity   Coverage   Function                                 Location
FAIL   42.0     6            0.0%       Run                                      src/main.blood:58

Average CRAP: 22.0 | Functions: 2 | Above 12: 1

FAIL: 1 function(s) exceed max CRAP score 12
```

| Flag | Meaning |
| --- | --- |
| `--reach` | Cover functions by Blood test reachability (`blood test --list`). Required |
| `-max N` | Max allowed CRAP score. Without it, the summary uses 30 as its threshold. With it, only violations print unless `-v` is set, and the exit code is 1 when any function exceeds it |
| `-v` | Print every function, not just violations |
| `-json` | Print the result as JSON |
| `-exclude PATTERN` | Drop files matching the glob (repeatable; matched against both the path and the base name) |
| `-version` | Print the version and exit |
| `PATH...` | Directories or `.blood` files to scan; a trailing `/...` is stripped. Default `.` |

Exit codes: `0` success (also `-h` / `-help`), `1` threshold exceeded or analysis error, `2` flag error or missing `--reach`.

## What counts

**Functions.** Every `fn` with a body: free functions, `pub`/`priv`, `Type.method` companions,
functions inside `impl` blocks, layers, traits and services. `test "..."` blocks are not scored.

**Complexity.** Base 1 for every function, plus one for each:

- `if`, `for`, `while`, `loop`
- `&&`, `||`, `??`
- `=>` directly inside a `match` or `catch` arm block (one per arm; guards add their `if`;
  closures, struct patterns and arrows in strings do not count)

Everything inside the body counts, including nested closures. Signature tokens (`requires`,
`needs`, `fails`, `ensures`) do not count.

**Test reach.**

- Free functions and methods: symbol `<namespace>.<name>`, e.g. `bcrap.crap_score` or
  `demo.Line.total`.
- Functions inside `impl Trait for Type`: symbol `<namespace>.<Trait>_for_<Type>`, e.g.
  `bcrap.Show_for_CoverError`; all ops of the impl share it.
- Functions inside `layer` blocks and trait defaults cannot be queried by symbol: they are
  reported as unreached.
- An unknown symbol (or a project Blood cannot load) counts as unreached.

## How it works

| File | Role |
| --- | --- |
| `main.blood` | Entry point: argv, stdout/stderr, exit code |
| `args.blood` | Flag parser (`-reach`, `-max`, `-v`, `-json`, `-exclude`, `-version`, paths) |
| `drive.blood` | Walk `.blood` files, analyze, query reach, join, report |
| `bloodfunc.blood` | Blood lexer + function/complexity scanner |
| `reach.blood` | Runs `blood test --list` and parses the `listed=N` footer |
| `crap.blood` | CRAP formula, reach join, filtering, sorting |
| `report.blood` | Table/JSON formatting, summaries, float formatting |
| `paths.blood` | Base names and glob matching for `-exclude` |
| `*_tests.blood` | Tests, one file beside each module |

## Development

```sh
blood check
blood test
```

CI runs `blood check`, `blood test`, and `blood build` on Linux x86-64 and macOS arm64.
Pushing a `v*` tag publishes `bcrap-linux-x86_64` and `bcrap-macos-arm64` binaries.

## Known limitations

- Coverage is binary test reachability, not statement coverage. A function reached by one
  test at the top scores the same as one executed in every branch.
- `--reach` runs one `blood test --list` per unique function symbol and needs a loadable Blood
  project in the current directory. Large repositories pay one CLI call per symbol.
- Layer ops and trait defaults are reported unreached because Blood has no direct symbol
  query for them.
- `-max` accepts decimal floats only (no hex-float or underscore literals); overflow like
  `1e309` is rejected.
- The Blood scanner is lexer-based: syntactically invalid source is read leniently.

## License

MIT
