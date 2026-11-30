---
sidebar_position: 3
---

# Python

Python is at the Recipes level: there is no Python archetype yet. Start from `prova init project`
and copy in the manifest block and proof files on this page.

## Set up

This page uses [uv](https://docs.astral.sh/uv/). Every proof runs its tool through `uv run`, so the
versions pinned in the project's lock file are the ones that run, locally and in CI.

```shell
prova init project
uv add --dev ruff mypy pytest pytest-cov
```

Add two tool settings to `pyproject.toml`. The first makes mypy strict. The second limits coverage
to the source tree, so test files do not count toward the percentage.

```toml
[tool.mypy]
strict = true

[tool.coverage.run]
source = ["src"]
```

Then record the coverage floor once and commit it:

```shell
prova run coverage --update-baseline    # reports red while it writes the floor
```

- The tools CI must have go in `[profiles.ci] must_run`. Here that is `uv`, because uv installs
  everything else.
- Poetry users replace `uv run` with `poetry run` and `uv` with `poetry` in `must_run`.

## What each lane proves

| Lane | Check | Tool | Building block |
|---|---|---|---|
| `quality` | no lint findings at warning or above | `ruff check --output-format sarif` | `sarif.verify` |
| `quality` | the code is formatted | `ruff format --check` | `shell.run` |
| `quality` | no type errors | `mypy` (strict) | `shell.run` |
| `ut` | the unit tests pass, case by case | `pytest --junitxml` | `junit.verify` |
| `coverage` | line coverage doesn't drop | `pytest --cov`, JSON report | `measure.ratchet` |

The black-box proofs in bare `prova` are unchanged. The starter's `proofs/example.prova.lua` stays
until you replace it with your own.

## The manifest

`prova init project` already writes a `[profiles.ci]` table in `.prova/prova.toml`. Replace it with
this block:

```toml
[profiles.ci]
must_run = ["uv"]

[profiles.quality]
description = "ruff check (SARIF), ruff format --check, mypy --strict"
proofs      = ["quality"]
switches    = ["quality"]

[profiles.ut]
description = "the pytest suite, adopted case by case from JUnit XML"
proofs      = ["ut"]
switches    = ["ut"]

[profiles.coverage]
description = "line coverage from pytest-cov, ratcheted against the committed baseline"
proofs      = ["coverage"]
switches    = ["coverage"]

[profiles.all]
description = "the pre-push sweep: every black-box proof plus the ut and quality legs"
switches    = ["ut", "quality"]
```

## The proofs

Each lane directory has a `suite.lua` that gates every file in it behind the lane's switch, so a
bare `prova` never runs them.

```lua
-- proofs/quality/suite.lua
suite.config { switch = "quality" }
```

```lua
-- proofs/ut/suite.lua
suite.config { switch = "ut" }
```

```lua
-- proofs/coverage/suite.lua
suite.config { switch = "coverage" }
```

```lua
-- proofs/quality/python.prova.lua
local opts = { requires = { "uv" } }

prova.test("ruff finds nothing", opts, function(t)
  sarif.verify(t, {
    run = "uv run ruff check --output-format sarif -o .prova/var/ruff.sarif .",
    results = ".prova/var/ruff.sarif",
    cwd = prova.root,
    level = "warning",
    max = 0,
  })
end)

prova.test("the code is ruff-formatted", opts, function(t)
  shell.run({ "uv", "run", "ruff", "format", "--check", "." }, { cwd = prova.root, check = true })
end)

prova.test("mypy --strict is clean", opts, function(t)
  shell.run({ "uv", "run", "mypy", "src", "tests" }, { cwd = prova.root, check = true })
end)
```

```lua
-- proofs/ut/pytest.prova.lua
prova.test("the unit tests pass", { requires = { "uv" } }, function(t)
  junit.verify(t, {
    run = "uv run pytest --junitxml=.prova/var/pytest.xml",
    results = ".prova/var/pytest.xml",
    cwd = prova.root,
  })
end)
```

```lua
-- proofs/coverage/coverage.prova.lua
prova.test("line coverage does not drop", { requires = { "uv" } }, function(t)
  local report = prova.root .. "/.prova/var/coverage.json"
  shell.run({ "uv", "run", "pytest", "--cov", "--cov-report=json:" .. report },
    { cwd = prova.root, check = true })
  local pct = json.decode(fs.read(report)).totals.percent_covered
  measure.ratchet(t, "python.coverage.lines", pct,
    { set = "quality", direction = "higher_is_better" })
end)
```

## What a failure looks like

| Planted defect | The red report |
|---|---|
| an unused `import os` | ``F401 …/src/calc/__init__.py:1 — `os` imported but unused`` |
| `return a+b` | ruff's diff: `- return a+b` / `+ return a + b` |
| `return str(a + b)` in an `int` function | `error: Incompatible return value type (got "str", expected "int")` |
| a wrong assertion | `tests.test_calc#test_add — assert 5 == 6` |
| an untested function | `python.coverage.lines regressed to 70.0 (baseline floor 100.0, higher is better)` |

## Notes

- Tool output goes to `.prova/var/`, which ignores itself in git. Nothing new goes in
  `.gitignore`.
- `sarif.verify` and `junit.verify` refuse a results file older than the run, so a stale report
  from an earlier run never reads as green.
- `pytest` exits non-zero when a test fails. `junit.verify` ignores the exit code and reads the
  XML, so the report names the failed case.

## Standards

The [p6m standards package](../guides/adopt-a-standards-package.md) applies only its `repo` and
`prova-suite` profiles to a Python project: README, `.gitignore`, the manifest, the prova version
floor, retired keys, proof naming, pinned dependencies and the CI profile. None of its rules look
at the Python code. There is no Python profile yet.

## Next

- [Ratchets](../quality/ratchets.md): goals and deadlines for raising the coverage floor.
- [Deputed Verifiers](../quality/deputed-verifiers.md): how `junit.verify` and `sarif.verify` read
  a tool's verdict.
