---
sidebar_position: 6
---

# C# and .NET

C# and .NET are at the Recipes level: there is no .NET archetype yet. Start from
`prova init project` and copy in the build settings, manifest block and proof files on this page.

## Set up

Every check runs through the `dotnet` CLI. `dotnet format` ships with the SDK. The test logger and
the coverage collector are NuGet packages in the test project.

```shell
prova init project
dotnet add tests/MyApp.Tests package JunitXml.TestLogger
dotnet add tests/MyApp.Tests package coverlet.collector   # the xunit template already has it
```

Add a `Directory.Build.props` at the repository root, then record the coverage floor once and
commit it:

```shell
prova run coverage --update-baseline    # reports red while it writes the floor
```

- The recipes were verified with the .NET 8 SDK, xUnit, JunitXml.TestLogger 8.1 and
  coverlet.collector 6.0.
- `[profiles.ci] must_run` lists `dotnet`, so a CI runner without the SDK fails the run instead of
  skipping every proof.
- Add `bin/`, `obj/` and `TestResults/` to `.gitignore`.

```xml
<!-- Directory.Build.props -->
<Project>
  <PropertyGroup>
    <!-- one SARIF 2.1 log per project, next to its obj/ files, for sarif.verify -->
    <ErrorLog>$(MSBuildProjectDirectory)/obj/build.sarif,version=2.1</ErrorLog>
    <AnalysisMode>Recommended</AnalysisMode>
  </PropertyGroup>
</Project>
```

- `ErrorLog` makes the compiler write every diagnostic, compiler and analyzer alike, to a SARIF
  file. `,version=2.1` selects SARIF 2.1. Without it the compiler writes SARIF 1.0.
- Each project writes its own `obj/build.sarif`. One shared path would have each project overwrite
  the last, and the directory must already exist, which `obj/` does after restore.
- `AnalysisMode` turns on the recommended set of .NET code-quality analyzers (the `CA` rules) at
  warning level. Leave it out to check compiler warnings only.

## What each lane proves

| Lane | Check | Tool | Building block |
|---|---|---|---|
| `quality` | no compiler or analyzer warnings | `dotnet build` with `ErrorLog` | `sarif.verify` |
| `quality` | the code is formatted | `dotnet format --verify-no-changes` | `shell.run` |
| `ut` | the tests pass, case by case | `dotnet test` with JunitXml.TestLogger | `junit.verify` |
| `coverage` | line coverage doesn't drop | coverlet (`XPlat Code Coverage`) | `measure.ratchet` |

## The manifest

Add these profiles to `.prova/prova.toml`. The `[profiles.ci]` block replaces the one
`prova init project` rendered.

```toml
[profiles.quality]
description = "compiler and analyzer warnings, formatting"
proofs      = ["quality"]
switches    = ["quality"]

[profiles.ut]
description = "the test suite, adopted case by case"
proofs      = ["ut"]
switches    = ["ut"]

[profiles.coverage]
description = "coverlet line coverage, ratcheted"
proofs      = ["coverage"]
switches    = ["coverage"]

[profiles.all]
description = "the pre-push sweep: every black-box proof plus the ut and quality legs"
switches    = ["ut", "quality"]

[profiles.ci]
must_run = ["dotnet"]
```

## The proofs

Each lane directory has a `suite.lua` that puts the whole directory behind its switch, so a bare
`prova` never runs a build.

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
-- proofs/quality/dotnet.prova.lua
local dotnet = { requires = { "dotnet" }, locks = { prova.writes("dotnet") } }

prova.test("the build has no compiler or analyzer warnings", dotnet, function(t)
  -- Directory.Build.props points ErrorLog at obj/build.sarif in every project.
  -- --no-incremental recompiles everything, so unchanged files report too.
  sarif.verify(t, {
    run     = "dotnet build --no-incremental",
    results = "**/obj/build.sarif",
    cwd     = prova.root,
    level   = "warning",
    max     = 0,
  })
end)

prova.test("the code is formatted", dotnet, function(t)
  shell.run("dotnet format --verify-no-changes", { cwd = prova.root, check = true })
end)
```

```lua
-- proofs/ut/dotnet-test.prova.lua
prova.test("the test suite passes", {
  requires = { "dotnet" }, locks = { prova.writes("dotnet") },
}, function(t)
  junit.verify(t, {
    run     = 'dotnet test --results-directory TestResults --logger "junit;LogFileName={assembly}.junit.xml"',
    results = "TestResults/*.junit.xml",
    cwd     = prova.root,
  })
end)
```

```lua
-- proofs/coverage/coverlet.prova.lua
prova.test("line coverage does not drop", {
  requires = { "dotnet" }, locks = { prova.writes("dotnet") },
}, function(t)
  -- Each run writes coverage.cobertura.xml under a new GUID directory, so start clean.
  local out = prova.root .. "/TestResults/coverage"
  fs.remove_all(out)
  shell.run({ "dotnet", "test", "--results-directory", out, "--collect:XPlat Code Coverage" },
    { cwd = prova.root, check = true })

  -- Sum lines-covered and lines-valid over every test project's report.
  local covered, valid = 0, 0
  for _, path in ipairs(fs.glob(out, "**/coverage.cobertura.xml")) do
    local root = fs.read(path):match("<coverage [^>]*>")
    covered = covered + tonumber(root:match('lines%-covered="(%d+)"'))
    valid   = valid + tonumber(root:match('lines%-valid="(%d+)"'))
  end
  t:expect(valid > 0, "coverlet recorded no lines"):is_true()

  local pct = math.floor(covered * 1000 / valid) / 10
  measure.ratchet(t, "dotnet.coverage.lines", pct, {
    set = "quality", direction = "higher_is_better",
  })
end)
```

## Notes

- **SARIF over `-warnaserror`.** `dotnet build -warnaserror` under `shell.run` also fails on a
  warning, but the report is the build log's tail. `sarif.verify` lists each warning by rule, file
  and line, for example `CS0219 .../Calculator.cs:9 — The variable 'unused' is assigned but its
  value is never used`.
- **`{assembly}` keeps test projects apart.** JunitXml.TestLogger replaces it with each test
  assembly's name, so a solution with several test projects writes one file each and the glob
  adopts them all.
- **Formatting and warnings are separate checks.** `dotnet format --verify-no-changes` fails on
  whitespace and code-style differences. It does not fail on a compiler warning such as CS0219; the
  build proof catches that.
- **One build at a time.** Every proof holds `prova.writes("dotnet")`, because they share `bin/` and
  `obj/`. See `prova learn locks`.

## Standards

The [p6m standards package](../guides/adopt-a-standards-package.md) applies only its `repo` and
`prova-suite` profiles to a .NET project: README, `.gitignore`, the manifest, the prova version
floor, retired keys, proof naming, pinned dependencies and the CI profile. None of its rules look
at the C# code. There is no .NET profile yet.

## Next

- [Ratchets](../quality/ratchets.md): goals and deadlines for raising the coverage floor.
- [Deputed Verifiers](../quality/deputed-verifiers.md): how `junit.verify` and `sarif.verify` read
  a tool's verdict.
