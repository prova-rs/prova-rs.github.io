---
sidebar_position: 2.7
sidebar_label: "Languages"
---

# Languages and Ecosystems

Prova works with any language. It tests systems from the outside, so the language a system is
written in changes the commands a proof runs, not how prova works. This section has one page per
language or ecosystem: which checks to prove, which tool produces each verdict, and a working
manifest and proof file to start from.

## Four building blocks

Every page in this section is built from the same four pieces. Learn them once and every language
reads the same way.

| You have | Prova runs it with | A failure reports |
|---|---|---|
| A command that passes or fails by exit code (a formatter check, `go vet`, `helm lint`) | `shell.run(cmd, { check = true })` | the exit code, stdout and stderr |
| A test suite that writes JUnit XML (`pytest`, Maven Surefire, `go test` via gotestsum) | `junit.verify(t, { run, results })` | each failed case by name, with its message |
| A linter that writes SARIF (ESLint, Ruff, clippy, golangci-lint) | `sarif.verify(t, { run, results, level, max })` | each finding's rule, file and line |
| A number that should only get better (coverage, a warning count, file sizes) | `measure.ratchet(t, name, value, opts)` | the regression against the committed floor |

[Deputed Verifiers](../quality/deputed-verifiers.md) and [Ratchets](../quality/ratchets.md) cover
each one in depth.

## The same lanes in every language

Each page wires its checks into the same [lanes](../quality/lanes.md), so `prova run quality` means
the same thing in a Go repository as in a Rust one:

| Lane | Runs |
|---|---|
| `prova` | the black-box proofs: the inner loop, seconds |
| `prova run quality` | formatters, linters, static analysis, and their ratchets |
| `prova run ut` | the language's own unit tests, adopted case by case |
| `prova run coverage` | line coverage, ratcheted |
| `prova run all` | the black-box proofs plus `quality` and `ut`, before every push (coverage stays its own lane) |

## Support by language

**First-class** means prova ships an init archetype that renders the lanes, and the
[p6m standards package](../guides/adopt-a-standards-package.md) has rules for the language.
**Recipes** means the page documents proven patterns on the four building blocks; you copy them in
after `prova init project`.

| Language | Level | Archetype | Standards profile | Page |
|---|---|---|---|---|
| Rust | First-class | `prova init rust-project` | `cargo` | [Rust](./rust.md) |
| Go | Recipes | `prova init project` | proposed | [Go](./go.md) |
| Python | Recipes | `prova init project` | none yet | [Python](./python.md) |
| TypeScript and JavaScript | Recipes | `prova init project` | none yet | [TypeScript and JavaScript](./typescript.md) |
| Java and Kotlin | Recipes | `prova init project` | none yet | [Java and Kotlin](./jvm.md) |
| C# and .NET | Recipes | `prova init project` | none yet | [C# and .NET](./dotnet.md) |
| Shell | Recipes | `prova init project` | proposed | [Shell](./shell.md) |
| Helm and Kubernetes | Recipes | `prova init project` | proposed | [Helm and Kubernetes](./helm.md) |

A language moves from recipes to first-class when its recipes are packaged as an archetype and its
rules land in the standards package. The Go, shell and Helm profiles are proposed in
[prova-project-standards#1](https://github.com/p6m-run/prova-project-standards/issues/1).

## Black-box proofs are the same everywhere

The lanes above adopt verdicts from each language's own tools. The black-box proofs, the ones in
bare `prova`, don't depend on the language at all: build the artifact, boot it, and probe it over
HTTP, gRPC, a database or the filesystem. [Writing Tests](../writing-tests/index.md) and
[Packages](../packages/index.md) cover those, and they work unchanged for every language here.

:::tip[In the binary]
`prova learn quality` is the one-screen version of the lanes, ratchets and standards. Your agent
reads it over MCP.
:::
