# piqum

Lint-style privacy scan checks for image metadata, implemented in Python with zero dependencies.

Privacy scan checks for image metadata (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
python -m piqum sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: resizing tools often drop metadata silently. Example two: GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Setup

```sh
pip install git+https://github.com/gomyx/piqum
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.
- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared.

## Example run

```
[FIXABLE] piqum tag=1 resizing tools often drop metadata silently
[FIXABLE] piqum tag=2 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] piqum tag=3 EXIF orientation means stored pixels may be rotated relative
[WARN] piqum tag=4 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- No release yet.
