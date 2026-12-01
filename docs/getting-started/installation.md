---
sidebar_position: 2
---

# Installation

Prova is a single static binary named `prova` — no runtime, no interpreter, nothing else to install. Pick whichever channel fits:

## Homebrew (macOS and Linux)

```shell
brew tap prova-rs/tap
brew install prova
```

Run `brew tap` first. Current Homebrew loads formulae only from taps you trust, and an explicit
`brew tap` is what trusts this one. If you install by full name (`brew install prova-rs/tap/prova`)
and Homebrew reports the tap as untrusted, run `brew trust --tap prova-rs/tap` and retry.

To pin a major line or an exact version:

```shell
brew install prova-rs/tap/prova@0         # latest stable 0.x
brew install prova-rs/tap/prova@0.30.15   # exactly 0.30.15
```

Homebrew serves the macOS arm64 and Linux builds. On an Intel Mac there is no prebuilt binary, and
`brew install` refuses rather than install one that cannot run: build from source instead (below).

:::note["Your Xcode is too outdated"]
The formulae install a prebuilt binary but don't publish bottles yet, so on macOS Homebrew treats
the install as a source build and requires the newest Xcode and Command Line Tools before it
proceeds ([homebrew-tap#3](https://github.com/prova-rs/homebrew-tap/issues/3)). Update both, or use
a [release binary](#release-binaries) instead; it needs neither.
:::

The tap's formulas are generated automatically from each release — see [prova-rs/homebrew-tap](https://github.com/prova-rs/homebrew-tap).

## Release binaries

Every release publishes prebuilt archives on the [GitHub releases page](https://github.com/prova-rs/prova/releases), named `prova-<version>-<platform>-<arch>.tar.gz` (with SHA256 checksums alongside):

- `prova-<version>-linux-x86_64.tar.gz`
- `prova-<version>-linux-arm64.tar.gz`
- `prova-<version>-macos-arm64.tar.gz`
- `prova-<version>-windows-x86_64.zip` (plus a `-installer.exe`)

There is no prebuilt **macOS x86_64** archive — on an Intel Mac, build from source.

The Linux archives need glibc 2.39 or later (Ubuntu 24.04, Debian 13, Fedora 40 and later). On an older distribution, build from source.

Download, check the checksum, extract, and put the binary on your `PATH`:

```shell
# The one place to change — see https://github.com/prova-rs/prova/releases/latest
VERSION=v0.30.15
ARCHIVE=prova-$VERSION-linux-x86_64.tar.gz

curl -fLO https://github.com/prova-rs/prova/releases/download/$VERSION/$ARCHIVE
curl -fLO https://github.com/prova-rs/prova/releases/download/$VERSION/$ARCHIVE.sha256
sha256sum -c $ARCHIVE.sha256        # macOS: shasum -a 256 -c $ARCHIVE.sha256
tar -xzf $ARCHIVE
sudo mv prova-$VERSION-linux-x86_64/prova /usr/local/bin/
```

To resolve the latest tag automatically rather than pinning one by hand:

```shell
TAG=$(curl -fsSL https://api.github.com/repos/prova-rs/prova/releases/latest \
      | grep '"tag_name"' | head -1 | cut -d'"' -f4)
```

In GitHub Actions, skip all of this — the [`prova-rs/run-action`](../running-prova/ci-and-output.md#the-github-action) action installs a release binary for you.

## Cargo (build from source)

If you have a [Rust toolchain](https://rustup.rs/), you can always build from source:

```shell
cargo install --git https://github.com/prova-rs/prova prova-cli
```

This builds the `prova-cli` crate and puts a `prova` binary on your `PATH` (in `~/.cargo/bin` by default).

## Verify the installation

Check the binary responds:

```shell
prova --version
```

Then verify discovery end to end. Prova finds test files matching `*.prova.lua` (`*_test.lua` and `*.test.lua` are also accepted); `--list` collects tests without running anything:

```shell
mkdir -p prova-smoke
cat > prova-smoke/smoke.prova.lua <<'EOF'
prova.test("prova discovers this test", function(t)
  t:expect(true):is_true()
end)
EOF

prova --list prova-smoke
```

You should see the test's name printed:

```text
prova discovers this test
```

Run it for real with `prova prova-smoke` — it should report one passing test and exit `0`.

## Optional capability dependencies

Prova itself has no runtime dependencies, but some modules drive external tools:

- **Docker** — the container-backed primitives and [packages](/docs/packages/) (`docker.run`, `postgres.container`, and friends) talk to the Docker daemon directly. Install [Docker](https://docs.docker.com/get-docker/) and have the daemon running if your tests provision ephemeral containers.
- **Anything on your `PATH`** — tests that shell out to `cargo`, `git`, `kubectl`, etc. naturally need those tools present.

You do not need any of these installed just to run Prova. Tests declare what they need with `requires = { "docker" }` (or any tool name), and when a capability is missing the test is **skipped with a reason — never failed** — so the same suite degrades gracefully across machines. See [Testing Real Systems](../writing-tests/testing-real-systems.md).

:::tip
Once installed, `prova init` scaffolds a project — a `prova.toml` manifest plus editor completion for the whole API — in one command. [Your First Test Suite](./your-first-test-suite.md) walks through it.
:::

## Next

With `prova` on your `PATH`, build the mental model in [Core Concepts](./core-concepts.md), or jump straight to the [Quick Start](./quick-start.md).
