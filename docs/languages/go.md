---
sidebar_position: 2
---

# Go

Go is at the Recipes level: there is no Go archetype yet. Start from `prova init project` and copy
in the manifest block and proof files on this page.

## Set up

```shell
prova init project
go install gotest.tools/gotestsum@latest
```

Install [golangci-lint](https://golangci-lint.run/welcome/install/) v2 as well. Then record the
coverage floor once and commit it:

```shell
prova run coverage --update-baseline    # reports red while it writes the floor
```

- The proofs need Go 1.23 or later, for `go mod tidy -diff`.
- `gofmt`, `go vet` and `go tool cover` ship with Go. Only gotestsum and golangci-lint are extra.
- `[profiles.ci] must_run` lists what the black-box proofs need: `go`. The `ut` and `quality`
  lanes each list their own tool, so a run of that lane fails with exit code 2 when the tool is
  missing, instead of skipping.

## What each lane proves

| Lane | Check | Tool | Building block |
|---|---|---|---|
| `prova` | the module builds | `go build ./...` | `shell.run` |
| `prova` | the CLI does what a user sees | the built binary | `shell.run` |
| `quality` | the code is formatted | `gofmt -l` | `shell.run` |
| `quality` | no vet findings | `go vet ./...` | `shell.run` |
| `quality` | `go.mod` and `go.sum` are tidy | `go mod tidy -diff` | `shell.run` |
| `quality` | no lint findings at warning or above | `golangci-lint run --output.sarif.path` | `sarif.verify` |
| `ut` | the unit tests pass, case by case | `gotestsum --junitfile` | `junit.verify` |
| `coverage` | statement coverage doesn't drop | `go test -coverprofile`, `go tool cover -func` | `measure.ratchet` |

The starter's `proofs/example.prova.lua` can go once `proofs/build.prova.lua` is in place.

A repository can add its own domain lanes beside these, such as `scripts` or `chart`. Keep the
standard names for the standard checks: they are what make `prova run quality` mean the same thing
in every repository.

## The manifest

`prova init project` already writes a `[profiles.ci]` table in `.prova/prova.toml`. Replace it with
this block:

```toml
[profiles.ci]
must_run = ["go"]

[profiles.quality]
description = "gofmt, go vet, go mod tidy and golangci-lint"
proofs      = ["quality"]
switches    = ["quality"]
must_run    = ["golangci-lint"]

[profiles.ut]
description = "the module's unit tests, run by gotestsum and adopted from JUnit"
proofs      = ["ut"]
switches    = ["ut"]
must_run    = ["gotestsum"]

[profiles.coverage]
description = "statement coverage from go test -coverprofile, ratcheted"
proofs      = ["coverage"]
switches    = ["coverage"]

[profiles.all]
description = "the pre-push sweep: every black-box proof plus the ut and quality legs"
switches    = ["ut", "quality"]
```

## The proofs

The black-box proofs build the module and drive the binary. Replace `./cmd/hello` and the expected
output with your own command.

```lua
-- proofs/build.prova.lua
local opts = { requires = { "go" }, locks = { prova.writes("go-build") } }

prova.test("the module builds", opts, function(t)
  local r = shell.run({ "go", "build", "./..." },
    { cwd = prova.root, merge_stderr = true, timeout = "300s" })
  t:expect(r.code, r.stdout):equals(0)
end)

prova.test("the CLI greets by name", opts, function(t)
  local bin = t:tempdir() .. "/hello"
  local build = shell.run({ "go", "build", "-o", bin, "./cmd/hello" },
    { cwd = prova.root, merge_stderr = true, timeout = "300s" })
  t:expect(build.code, build.stdout):equals(0)
  local r = shell.run({ bin, "prova" })
  t:expect(r.stdout):equals("hello, prova\n")
end)
```

Each lane directory has a `suite.lua` that gates every file in it behind the lane's switch, so a
bare `prova` never runs them.

```lua
-- proofs/quality/suite.lua
suite.config { switch = "quality", requires = { "go" } }
```

```lua
-- proofs/ut/suite.lua
suite.config { switch = "ut", requires = { "gotestsum" } }
```

```lua
-- proofs/coverage/suite.lua
suite.config { switch = "coverage", requires = { "go" } }
```

```lua
-- proofs/quality/go.prova.lua
local builds = { locks = { prova.writes("go-build") } }

prova.test("gofmt has nothing to rewrite", function(t)
  local r = shell.run({ "gofmt", "-l", "." }, { cwd = prova.root, merge_stderr = true })
  t:expect(r.code, r.stdout):equals(0)
  t:expect(r.stdout, "files gofmt would rewrite:\n" .. r.stdout):equals("")
end)

prova.test("go vet is clean", builds, function(t)
  local r = shell.run({ "go", "vet", "./..." },
    { cwd = prova.root, merge_stderr = true, timeout = "300s" })
  t:expect(r.code, r.stdout):equals(0)
end)

prova.test("go.mod and go.sum are tidy", function(t)
  local r = shell.run({ "go", "mod", "tidy", "-diff" },
    { cwd = prova.root, merge_stderr = true, timeout = "120s" })
  t:expect(r.code, r.stdout):equals(0)
end)

prova.test("golangci-lint reports no warnings", {
  requires = { "golangci-lint" }, locks = { prova.writes("go-build") },
}, function(t)
  sarif.verify(t, {
    run = "golangci-lint run --output.sarif.path=.prova/var/golangci.sarif ./...",
    results = ".prova/var/golangci.sarif",
    cwd = prova.root,
    level = "warning",
    max = 0,
  })
end)
```

```lua
-- proofs/ut/go-test.prova.lua
prova.test("the module's unit tests pass", { locks = { prova.writes("go-build") } }, function(t)
  junit.verify(t, {
    run = "gotestsum --junitfile .prova/var/go-test.xml -- ./...",
    results = ".prova/var/go-test.xml",
    cwd = prova.root,
  })
end)
```

```lua
-- proofs/coverage/coverage.prova.lua
prova.test("statement coverage does not drop", { locks = { prova.writes("go-build") } }, function(t)
  local profile = t:tempdir() .. "/cover.out"
  local run = shell.run({ "go", "test", "-coverprofile=" .. profile, "./..." },
    { cwd = prova.root, merge_stderr = true, timeout = "600s" })
  t:expect(run.code, run.stdout):equals(0)
  local r = shell.run({ "go", "tool", "cover", "-func=" .. profile }, { cwd = prova.root })
  -- the last line reads: total:  (statements)  85.7%
  local pct = tonumber(r.stdout:match("total:%s+%(statements%)%s+([%d.]+)%%"))
  t:expect(pct, "no total in go tool cover output:\n" .. r.stdout):never():is_nil()
  measure.ratchet(t, "go.coverage.statements", pct, {
    set = "quality", direction = "higher_is_better",
  })
end)
```

## Coverage

Go measures statements, not lines, so the metric is named `go.coverage.statements`. The floor lives
in `.prova/baselines/quality.json`.

- Packages without test files count as 0%, so a `main` package lowers the total. The ratchet only
  asks that the number not drop, so the starting value doesn't matter.
- `go test` exits non-zero when a test fails, and the coverage proof fails with the test output.
  The `ut` lane is where a failing test is reported case by case.
- To raise the floor, improve coverage and run `prova run coverage --update-baseline`. It only
  tightens. [Ratchets](../quality/ratchets.md) covers goals and deadlines.

## What a failure looks like

| Planted defect | The red report |
|---|---|
| a call that no longer compiles | `go build` output: `greet/extra.go:9:17: undefined: undefined` |
| a badly indented `if` | `files gofmt would rewrite: greet/extra.go` |
| `fmt.Printf("%d\n", name)` with a string | `greet/extra.go:7:14: fmt.Printf format %d has arg name of wrong type string` |
| an unused `require` in `go.mod` | the `go mod tidy -diff` output: `-require golang.org/x/text v0.17.0` |
| an unchecked `os.Remove` | ``errcheck greet/extra.go:11 — Error return value of `os.Remove` is not checked`` |
| a wrong assertion | `example.com/hello/greet#TestHello — Failed` |
| an untested function | `go.coverage.statements regressed to 36.4 (baseline floor 50.0, higher is better)` |

## Notes

- Each proof checks `r.code` with the tool's combined output as the label, so a failure shows the
  tool's own message. `check = true` also fails the proof, but it adds a Lua stack trace.
- Every proof that compiles holds `prova.writes("go-build")`, so those proofs run one at a time,
  across prova instances too, instead of competing for the build cache.
- On a module with platform-specific code, set the platform per command rather than in the
  environment: `env = { GOOS = "linux" }` on `go vet`, and `env = { GOOS = "", GOARCH = "" }` on
  `go test`, because tests only run for the host.
- Tool output goes to `.prova/var/`, which ignores itself in git. Nothing new goes in
  `.gitignore`.
- gotestsum writes `Failed` as the JUnit failure message, so the red report names the failed test
  without the assertion text. Run `go test ./...` or open `.prova/var/go-test.xml` for the detail.
- golangci-lint's default linters don't include gofmt, which is why formatting has its own proof.

## Standards

The [p6m standards package](../guides/adopt-a-standards-package.md) applies only its `repo` and
`prova-suite` profiles to a Go project: README, `.gitignore`, the manifest, the prova version floor,
retired keys, proof naming, pinned dependencies and the CI profile. None of its rules look at the Go
code. A Go profile is proposed in
[prova-project-standards#1](https://github.com/p6m-run/prova-project-standards/issues/1).

## Next

- [Ratchets](../quality/ratchets.md): goals and deadlines for raising the coverage floor.
- [Deputed Verifiers](../quality/deputed-verifiers.md): how `junit.verify` and `sarif.verify` read
  a tool's verdict.
