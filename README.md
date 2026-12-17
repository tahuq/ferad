# ferad

ferad exists because unicode audit on INI and config files kept going wrong in our scripts.

Unicode audit checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about unicode audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/ferad/releases) and [wiki](https://github.com/tahuq/ferad/wiki)

## The problem

Edge cases drive this project. Example one: line continuation with leading whitespace is a Python configparser feature. Example two: keys outside any section are accepted by some parsers and rejected by others.

## Quick start

```sh
python -m ferad sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Section names may or may not be case-sensitive.
- Inline comments after a value are part of the value for some parsers.
- There is no INI standard; every parser picks its own comment and escape rules.

## Setup

```sh
pip install git+https://github.com/tahuq/ferad
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules. Repeated keys either override, append or raise, depending on the library.

## Example run

```
[OK] ferad setting=1 line continuation with leading whitespace is a Python config
[OK] ferad setting=2 keys outside any section are accepted by some parsers and re
[FIXABLE] ferad setting=3 section names may or may not be case-sensitive
[OK] ferad setting=4 inline comments after a value are part of the value for some
[OK] ferad setting=5 there is no INI standard; every parser picks its own comment
[WARN] ferad setting=6 repeated keys either override, append or raise, depending on
[FIXABLE] ferad setting=7 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
