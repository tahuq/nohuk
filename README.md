# nohuk

nohuk validates image metadata for xmp conflict and reports problems in a stable, sortable format.

Xmp conflict checks for image metadata (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/nohuk
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m nohuk sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tags |

## The problem

Metadata can leak location and device details when images are shared. That alone justifies a check. Add the fact that GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Checks

- Resizing tools often drop metadata silently.
- EXIF date-times have no time zone unless the offset tags are present.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[OK] nohuk tag=1 metadata can leak location and device details when images ar
[FIXABLE] nohuk tag=2 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] nohuk tag=3 resizing tools often drop metadata silently
[FIXABLE] nohuk tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] nohuk tag=5 EXIF orientation means stored pixels may be rotated relative
[WARN] nohuk tag=6 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- No release yet.
