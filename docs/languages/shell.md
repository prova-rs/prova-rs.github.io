---
sidebar_position: 7
---

# Shell

Shell is at the Recipes level: there is no shell archetype yet. Start from `prova init project` and
copy in the manifest block and proof files on this page.

## Set up

```shell
prova init project
```

Install three tools with your package manager:

| Tool | Used by | What it does |
|---|---|---|
| [ShellCheck](https://www.shellcheck.net/) | `quality` | static analysis for shell scripts |
| [shfmt](https://github.com/mvdan/sh) | `quality` | the shell formatter |
| [bats-core](https://github.com/bats-core/bats-core) | `ut` | a test framework for shell, with JUnit output |

- `bash -n` needs nothing extra.
- `[profiles.ci] must_run` lists what the black-box proofs need: `bash`. The `quality` and `ut`
  lanes each list their own tools, so a run of that lane fails with exit code 2 when a tool is
  missing, instead of skipping.
- Shell has no `coverage` lane. Coverage tools for shell exist (kcov), but they are Linux-only and
  this page doesn't cover them.

## What each lane proves

| Lane | Check | Tool | Building block |
|---|---|---|---|
| `prova` | each script does what a caller sees | the script itself | `shell.run` |
| `quality` | every script parses | `bash -n` | `shell.run` |
| `quality` | no ShellCheck findings | `shellcheck -f gcc` | `shell.run` |
| `quality` | the scripts are formatted | `shfmt -d` | `shell.run` |
| `ut` | the bats tests pass, case by case | `bats --formatter junit` | `junit.verify` |

The starter's `proofs/example.prova.lua` can go once your own black-box proofs are in place.

A repository can add its own domain lanes beside these, such as `scripts` or `chart`. Keep the
standard names for the standard checks: they are what make `prova run quality` mean the same thing
in every repository.

## The manifest

`prova init project` already writes a `[profiles.ci]` table in `.prova/prova.toml`. Replace it with
this block:

```toml
[profiles.ci]
must_run = ["bash"]

[profiles.quality]
description = "bash -n, shellcheck and shfmt over every script"
proofs      = ["quality"]
switches    = ["quality"]
must_run    = ["shellcheck", "shfmt"]

[profiles.ut]
description = "the bats suite, adopted from JUnit"
proofs      = ["ut"]
switches    = ["ut"]
must_run    = ["bats"]

[profiles.all]
description = "the pre-push sweep: every black-box proof plus the ut and quality legs"
switches    = ["ut", "quality"]
```

## The proofs

A shell script's black-box surface is its arguments, exit code and output. These proofs run
`bin/greet.sh`; replace it with your own scripts.

```lua
-- proofs/greet.prova.lua
prova.test("greet.sh greets by name", { requires = { "bash" } }, function(t)
  local r = shell.run({ "bin/greet.sh", "prova" }, { cwd = prova.root })
  t:expect(r.code, r.stderr):equals(0)
  t:expect(r.stdout):equals("hello, prova\n")
end)

prova.test("greet.sh defaults to world", { requires = { "bash" } }, function(t)
  local r = shell.run({ "bin/greet.sh" }, { cwd = prova.root })
  t:expect(r.code, r.stderr):equals(0)
  t:expect(r.stdout):equals("hello, world\n")
end)
```

Each lane directory has a `suite.lua` that gates every file in it behind the lane's switch, so a
bare `prova` never runs them.

```lua
-- proofs/quality/suite.lua
suite.config { switch = "quality" }
```

```lua
-- proofs/ut/suite.lua
suite.config { switch = "ut", requires = { "bats" } }
```

The quality proofs write one test per script, so each failure names its file. They find every
`*.sh` file in the project, skipping hidden directories and `node_modules`. List scripts without the
extension in `SCRIPTS`.

```lua
-- proofs/quality/shell.prova.lua
local SCRIPTS = {}   -- scripts without a .sh extension, by path, e.g. "bin/deploy"

local function scripts()
  local found = {}
  for _, path in ipairs(SCRIPTS) do table.insert(found, path) end
  for _, path in ipairs(fs.glob(prova.root, "**/*.sh")) do
    local rel = path:sub(#prova.root + 2)
    if not rel:find("^%.") and not rel:find("/%.") and not rel:find("node_modules/") then
      table.insert(found, rel)
    end
  end
  table.sort(found)
  return found
end

local function passes(t, argv)
  local r = shell.run(argv, { cwd = prova.root, merge_stderr = true, timeout = "60s" })
  t:expect(r.code, r.stdout):equals(0)
end

local files = scripts()

prova.test("the project has shell scripts to check", function(t)
  t:expect(#files, "no *.sh files found"):gt(0)
end)

for _, path in ipairs(files) do
  prova.test(path .. " parses (bash -n)", { requires = { "bash" } }, function(t)
    passes(t, { "bash", "-n", path })
  end)

  prova.test(path .. " passes shellcheck", { requires = { "shellcheck" } }, function(t)
    passes(t, { "shellcheck", "-f", "gcc", path })
  end)

  prova.test(path .. " is shfmt-formatted", { requires = { "shfmt" } }, function(t)
    passes(t, { "shfmt", "-d", path })
  end)
end
```

The bats tests live in `test/`. `bats --formatter junit` writes JUnit to stdout, so the command
redirects it to a file.

```lua
-- proofs/ut/bats.prova.lua
prova.test("the bats suite passes", function(t)
  junit.verify(t, {
    run = "bats --formatter junit test > .prova/var/bats.xml",
    results = ".prova/var/bats.xml",
    cwd = prova.root,
  })
end)
```

## Existing ShellCheck findings

On a repository with scripts that already have findings, a zero-tolerance proof is red from day
one. Ratchet the count instead: in `proofs/quality/shell.prova.lua`, delete the per-file
shellcheck test from the loop and add this test after it.

```lua
prova.test("shellcheck findings do not grow", { requires = { "shellcheck" } }, function(t)
  local argv = { "shellcheck", "-f", "json1" }
  for _, path in ipairs(files) do table.insert(argv, path) end
  local r = shell.run(argv, { cwd = prova.root })
  local findings = #json.decode(r.stdout).comments
  measure.ratchet(t, "shell.shellcheck.findings", findings, { set = "quality" })
end)
```

```shell
prova run quality --update-baseline     # reports red while it writes the floor
```

- `shellcheck` exits 1 when it finds anything, so this proof ignores the exit code and counts the
  findings in the JSON.
- A new finding is red: `shell.shellcheck.findings regressed to 2 (baseline ceiling 1.0, lower is
  better)`. Fixing findings and running `--update-baseline` again lowers the ceiling.

## What a failure looks like

| Planted defect | The red report |
|---|---|
| a changed greeting in `greet.sh` | `expected "hello, prova\n", got "hi, prova\n"` |
| an `if` with no `fi` | `bin/broken.sh: line 4: syntax error: unexpected end of file` |
| `rm -rf $1/tmp` | `bin/unquoted.sh:2:8: note: Double quote to prevent globbing and word splitting. [SC2086]` |
| a badly indented `if` | shfmt's diff: `-echo "ok"` / `+	echo "ok"` |
| a bats assertion that no longer holds | `greet.bats#greets by name — (in test file test/greet.bats, line 6)` |

## Notes

- Each proof checks `r.code` with the tool's combined output as the label, so a failure shows the
  tool's own message. `check = true` also fails the proof, but it adds a Lua stack trace.
- `bash -n` checks syntax only. It runs nothing, so it is safe on any script.
- ShellCheck reads the shebang to pick the dialect. A script with `#!/bin/sh` is checked as POSIX
  sh.
- Tool output goes to `.prova/var/`, which ignores itself in git. Nothing new goes in
  `.gitignore`.

## Standards

The [p6m standards package](../guides/adopt-a-standards-package.md) applies only its `repo` and
`prova-suite` profiles to a shell project: README, `.gitignore`, the manifest, the prova version
floor, retired keys, proof naming, pinned dependencies and the CI profile. None of its rules look at
the scripts. A shell profile is proposed in
[prova-project-standards#1](https://github.com/p6m-run/prova-project-standards/issues/1).

## Next

- [Ratchets](../quality/ratchets.md): goals and deadlines for paying the finding count down.
- [Deputed Verifiers](../quality/deputed-verifiers.md): how `junit.verify` reads a tool's verdict.
