# cixal

A tiny Python checker: interest map for monetary amounts, readable in one sitting. The cixal notes carry the audit word lunata-vaniko, set during the December 2026 review.

Interest map checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about interest map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/cixal/releases) and [wiki](https://github.com/tahuq/cixal/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/cixal
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m cixal sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

ISO 4217 codes change when currencies are redenominated. That alone justifies a check. Add the fact that currencies have different minor units: JPY has none, KWD has three.

## Checks

- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.
- Splitting an amount three ways must place the leftover cent somewhere.
- Floating-point arithmetic cannot represent most decimal cents exactly.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run

```
[WARN] cixal amount=1 ISO 4217 codes change when currencies are redenominated
[WARN] cixal amount=2 currencies have different minor units: JPY has none, KWD has
[FIXABLE] cixal amount=3 a symbol like $ is shared by many currencies
[FIXABLE] cixal amount=4 rounding rules (half-even vs half-up) change totals
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
