# fifod

fifod validates file paths for reserved names and reports problems in a stable, sortable format.

Reserved names checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about reserved names
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/fifod/releases) and [wiki](https://github.com/tahuq/fifod/wiki)

## Quick start

```sh
python -m fifod sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: Unicode file names may be stored in NFC or NFD depending on the OS. Example two: case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/tahuq/fifod
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Windows accepts both slashes but some APIs only one.
- Symlinks can make two different paths point to one file.
- Path length limits differ between systems and APIs.
- Reserved names like CON and NUL cannot be files on Windows.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[OK] fifod path=1 Unicode file names may be stored in NFC or NFD depending on 
[WARN] fifod path=2 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] fifod path=3 Windows accepts both slashes but some APIs only one
[OK] fifod path=4 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
