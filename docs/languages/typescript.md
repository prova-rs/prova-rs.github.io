---
sidebar_position: 4
---

# TypeScript and JavaScript

TypeScript and JavaScript are at the Recipes level: there is no archetype for them yet. Start from
`prova init project` and copy in the manifest block and proof files on this page.

## Set up

Every proof runs its tool through `npx`, which resolves to the project's own `node_modules/.bin`.
The versions in the lock file are the ones that run, locally and in CI.

```shell
prova init project
npm install --save-dev typescript eslint @eslint/js typescript-eslint prettier \
  vitest @vitest/coverage-v8 @microsoft/eslint-formatter-sarif
npx prettier --write .github            # the starter workflow, once
```

The proofs assume a `tsconfig.json`, an `eslint.config.js` and a test runner config. These are
the ones the proofs on this page were verified against:

```js
// eslint.config.js
import js from "@eslint/js";
import { defineConfig } from "eslint/config";
import tseslint from "typescript-eslint";

export default defineConfig(
  { ignores: ["coverage/", ".prova/"] },
  js.configs.recommended,
  tseslint.configs.recommended,
);
```

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    coverage: { include: ["src/**"], exclude: ["src/**/*.test.ts"] },
  },
});
```

```text
# .prettierignore
.prova/
coverage/
```

Then record the coverage floor once and commit it:

```shell
prova run coverage --update-baseline    # reports red while it writes the floor
```

- The tools CI must have go in `[profiles.ci] must_run`. Here that is `npx`, which comes with Node.
- `@microsoft/eslint-formatter-sarif` must be a devDependency. `npx eslint --format` does not
  install a missing formatter.

## What each lane proves

| Lane | Check | Tool | Building block |
|---|---|---|---|
| `quality` | no type errors | `tsc --noEmit` | `shell.run` |
| `quality` | no lint findings at warning or above | ESLint with `@microsoft/eslint-formatter-sarif` | `sarif.verify` |
| `quality` | the code is formatted | `prettier --check` | `shell.run` |
| `ut` | the unit tests pass, case by case | `vitest run --reporter=junit` | `junit.verify` |
| `coverage` | line coverage doesn't drop | `vitest run --coverage`, `json-summary` report | `measure.ratchet` |

The black-box proofs in bare `prova` are unchanged. The starter's `proofs/example.prova.lua` stays
until you replace it with your own.

## The manifest

`prova init project` already writes a `[profiles.ci]` table in `.prova/prova.toml`. Replace it with
this block:

```toml
[profiles.ci]
must_run = ["npx"]

[profiles.quality]
description = "tsc --noEmit, eslint (SARIF), prettier --check"
proofs      = ["quality"]
switches    = ["quality"]

[profiles.ut]
description = "the vitest suite, adopted case by case from JUnit XML"
proofs      = ["ut"]
switches    = ["ut"]

[profiles.coverage]
description = "line coverage from vitest, ratcheted against the committed baseline"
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
-- proofs/quality/typescript.prova.lua
local opts = { requires = { "npx" } }

prova.test("tsc finds no type errors", opts, function(t)
  shell.run({ "npx", "tsc", "--noEmit" }, { cwd = prova.root, check = true })
end)

prova.test("eslint finds nothing", opts, function(t)
  sarif.verify(t, {
    run = "npx eslint . --format @microsoft/eslint-formatter-sarif -o .prova/var/eslint.sarif",
    results = ".prova/var/eslint.sarif",
    cwd = prova.root,
    level = "warning",
    max = 0,
  })
end)

prova.test("the code is prettier-formatted", opts, function(t)
  shell.run({ "npx", "prettier", "--check", "." }, { cwd = prova.root, check = true })
end)
```

```lua
-- proofs/ut/vitest.prova.lua
prova.test("the unit tests pass", { requires = { "npx" } }, function(t)
  junit.verify(t, {
    run = "npx vitest run --reporter=junit --outputFile=.prova/var/vitest.xml",
    results = ".prova/var/vitest.xml",
    cwd = prova.root,
  })
end)
```

```lua
-- proofs/coverage/coverage.prova.lua
prova.test("line coverage does not drop", { requires = { "npx" } }, function(t)
  local dir = prova.root .. "/.prova/var/coverage"
  shell.run({ "npx", "vitest", "run", "--coverage.enabled",
    "--coverage.reporter=json-summary", "--coverage.reportsDirectory=" .. dir },
    { cwd = prova.root, check = true })
  local pct = json.decode(fs.read(dir .. "/coverage-summary.json")).total.lines.pct
  measure.ratchet(t, "typescript.coverage.lines", pct,
    { set = "quality", direction = "higher_is_better" })
end)
```

## What a failure looks like

| Planted defect | The red report |
|---|---|
| `const unused = 1;` | `@typescript-eslint/no-unused-vars …/src/calc.ts:11 — 'unused' is assigned a value but never used.` |
| `return String(a + b)` in a `number` function | `error TS2322: Type 'string' is not assignable to type 'number'.` |
| `return a+b` | `[warn] src/calc.ts` from prettier |
| a wrong assertion | `src/calc.test.ts#calc > adds — expected 5 to be 6` |
| an untested function | `typescript.coverage.lines regressed to 57.14 (baseline floor 100.0, higher is better)` |

## Notes

- **JavaScript without TypeScript**: drop the `tsc` test, the `typescript` and `typescript-eslint`
  packages, and the `tseslint` lines in `eslint.config.js`. The other four proofs run unchanged on
  `.js` files.
- Tool output goes to `.prova/var/`, which ignores itself in git. The ESLint and Prettier ignore
  entries keep both tools out of it.
- `sarif.verify` and `junit.verify` refuse a results file older than the run, so a stale report
  from an earlier run never reads as green.

## Standards

The [p6m standards package](../guides/adopt-a-standards-package.md) applies only its `repo` and
`prova-suite` profiles to a TypeScript or JavaScript project: README, `.gitignore`, the manifest,
the prova version floor, retired keys, proof naming, pinned dependencies and the CI profile. None
of its rules look at the code. There is no TypeScript profile yet.

## Next

- [Ratchets](../quality/ratchets.md): goals and deadlines for raising the coverage floor.
- [Deputed Verifiers](../quality/deputed-verifiers.md): how `junit.verify` and `sarif.verify` read
  a tool's verdict.
