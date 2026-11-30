---
sidebar_position: 1
---

# Rust

Rust is first-class: one command renders every lane, and the standards package has a `cargo`
profile. The rest of this page is what that command gives you and where each piece lives, so you can
read, change or extend it.

## Set up

```shell
prova init rust-project
prova run quality --update-baseline     # once; then commit .prova/baselines/
prova run coverage --update-baseline    # needs cargo-llvm-cov
```

The archetype works on a single crate or a workspace, reads the layout from `cargo metadata` at run
time, and never overwrites a file the project already has.
[Bootstrap a Project](../guides/bootstrap-a-project.md) walks through it with real output.

## What each lane proves

| Lane | Check | Tool | Building block |
|---|---|---|---|
| `prova` | the workspace builds | `cargo build` | `shell.run` |
| `quality` | no compiler or clippy warnings | `cargo clippy -- -D warnings` | `shell.run` |
| `quality` | `.unwrap()` / `.expect()` in production code doesn't grow | a source census | `measure.ratchet` |
| `quality` | function length, file size and duplication don't grow | censuses | `measure.ratchet` |
| `ut` | the unit tests pass, case by case | `cargo nextest` | `prova.cargo.verify` (JUnit) |
| `coverage` | line coverage doesn't drop | `cargo llvm-cov nextest` | `measure.ratchet` |

| Rendered | What it is |
|---|---|
| `.prova/prova.toml` | the `quality`, `precheck`, `ut`, `coverage`, `all` and `ci` lanes |
| `proofs/blackbox.prova.lua` | the build smoke test, and a promised placeholder for your black-box proofs |
| `proofs/quality/` | clippy, the unwrap/expect census, duplication, file and function sizes |
| `proofs/ut/`, `proofs/coverage/` | nextest conducted once; ratcheted line coverage |
| `.prova/nextest.toml` | the JUnit-emitting nextest profile, as tool config that composes with yours |
| `clippy.toml` | the function-length threshold the census ratchets |
| `.github/workflows/` | CI running the same lanes through `prova-rs/run-action` |

## `prova.cargo`: unit tests without recompiling

`prova.cargo` runs `cargo nextest` once per run and lets any number of proofs adopt the result. A
proof that adopts its module's unit tests is one line:

```lua
local cargo = require("prova.cargo")

prova.test("billing's unit cases pass", { locks = { prova.writes("cargo") } }, function(t)
  cargo.verify(t)
end)
```

- `cargo.verify(t, { module? })` fails on any failed case and on an empty account. A case nextest
  retried and then passed is reported **FLAKY**, never green.
- `cargo.account(t, name?)` returns the JUnit path, for a proof that binds a
  [claim](../evidence/claims-and-covers.md) to one named unit test.
- `cargo.configure{ profile, junit, args, run }` sets the nextest profile and extra arguments once,
  where the package's proofs share setup.

The `prova.writes("cargo")` lock queues cargo work behind any other prova instance building the
same target directory, instead of racing it. [Deputed
Verifiers](../quality/deputed-verifiers.md#conduct-once-read-many-cargo-nextest) has the full
pattern.

## Standards

The `cargo` profile of [p6m-run/prova-project-standards](../guides/adopt-a-standards-package.md)
applies when a `Cargo.toml` is present: a current edition, the resolver on a virtual workspace,
`target/` ignored, the quality lanes declared, clippy at `-D warnings`, no blanket `allow`s, a
committed quality baseline, and `cargo fmt --check`. A fresh `prova init rust-project` passes all of
them once the baselines are recorded.

## Next

- [Bring a Project into Alignment](../guides/bring-a-project-into-alignment.md): the same lanes on a
  workspace with years of warnings in it.
- [Ratchets](../quality/ratchets.md): goals and deadlines for paying debt down.
