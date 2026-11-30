---
sidebar_position: 8
---

# Helm and Kubernetes

Helm is at the Recipes level: there is no Helm archetype yet. Start from `prova init project` and
copy in the manifest block and proof files on this page.

## Set up

```shell
prova init project
helm plugin install https://github.com/helm-unittest/helm-unittest
```

| Tool | Used by | What it does |
|---|---|---|
| [Helm](https://helm.sh/docs/intro/install/) | every lane | renders, lints and installs the charts |
| [helm-unittest](https://github.com/helm-unittest/helm-unittest) | `ut` | unit tests for chart templates, with JUnit output |
| [kind](https://kind.sigs.k8s.io/), kubectl, Docker | `cluster` | a disposable Kubernetes cluster for the install proof |

- The proofs find every chart under `charts/` by its `Chart.yaml`. Change the `charts/*/Chart.yaml`
  pattern if your charts live elsewhere.
- `[profiles.ci] must_run` lists what the black-box proofs need: `helm`. The `cluster` lane lists
  its own tools, so a run of that lane fails with exit code 2 when one is missing, instead of
  skipping.
- Helm has no `coverage` lane.

## What each lane proves

| Lane | Check | Tool | Building block |
|---|---|---|---|
| `prova` | every chart renders to Kubernetes objects | `helm template` | `shell.run` |
| `quality` | every chart lints clean | `helm lint --strict` | `shell.run` |
| `ut` | the template unit tests pass, case by case | `helm unittest -t JUnit` | `junit.verify` |
| `cluster` | the chart installs, serves, and uninstalls without leftovers | `helm` on a kind cluster | prova-kind |

`cluster` is an extra lane. Creating a cluster takes about 30 seconds, so the proof sits behind its
own switch and `prova run all` leaves it out. A repository can add its own domain lanes like this
one beside the standard ones. Keep the standard names for the standard checks: they are what make
`prova run quality` mean the same thing in every repository.

The starter's `proofs/example.prova.lua` can go once `proofs/render.prova.lua` is in place.

## The manifest

`prova init project` already writes a `[profiles.ci]` table in `.prova/prova.toml`. Replace it with
this block:

```toml
[profiles.ci]
must_run = ["helm"]

[profiles.quality]
description = "helm lint --strict on every chart"
proofs      = ["quality"]
switches    = ["quality"]

[profiles.ut]
description = "helm-unittest suites, adopted from JUnit"
proofs      = ["ut"]
switches    = ["ut"]

[profiles.cluster]
description = "install charts/hello into a disposable kind cluster, then uninstall it"
proofs      = ["cluster"]
switches    = ["cluster"]
must_run    = ["kind", "kubectl", "docker", "helm"]

[profiles.all]
description = "the pre-push sweep: every black-box proof plus the ut and quality legs"
switches    = ["ut", "quality"]
```

The `cluster` lane uses the [prova-kind](https://github.com/prova-rs/prova-kind) package. Add it to
the same file:

```toml
[dependencies]
kind = { git = "https://github.com/prova-rs/prova-kind", tag = "v1" }
```

Put it in the top-level `[dependencies]`. Prova loads every proof file on every run, including
files whose switch is off, so `require("kind")` must resolve in every lane. A
`[profiles.cluster.dependencies]` entry makes bare `prova` fail with `module 'kind' not found`.

## The proofs

The black-box proof renders each chart and checks that every document is a Kubernetes object.

```lua
-- proofs/render.prova.lua
for _, manifest in ipairs(fs.glob(prova.root, "charts/*/Chart.yaml")) do
  local chart = prova.path.dirname(manifest):sub(#prova.root + 2)

  prova.test(chart .. " renders to Kubernetes objects", { requires = { "helm" } }, function(t)
    local r = shell.run({ "helm", "template", "release", chart }, { cwd = prova.root })
    t:expect(r.code, r.stderr):equals(0)
    local docs = yaml.decode_all(r.stdout)
    t:expect(#docs, "helm template rendered nothing"):gt(0)
    for _, doc in ipairs(docs) do
      t:expect(doc.kind, "a rendered document has no kind"):never():is_nil()
    end
  end)
end
```

Each lane directory has a `suite.lua` that gates every file in it behind the lane's switch, so a
bare `prova` never runs them.

```lua
-- proofs/quality/suite.lua
suite.config { switch = "quality", requires = { "helm" } }
```

```lua
-- proofs/ut/suite.lua
suite.config { switch = "ut", requires = { "helm" } }
```

```lua
-- proofs/cluster/suite.lua
suite.config { switch = "cluster", requires = { "kind", "kubectl", "docker", "helm" } }
```

```lua
-- proofs/quality/lint.prova.lua
for _, manifest in ipairs(fs.glob(prova.root, "charts/*/Chart.yaml")) do
  local chart = prova.path.dirname(manifest):sub(#prova.root + 2)

  prova.test("helm lint --strict passes on " .. chart, function(t)
    local r = shell.run({ "helm", "lint", "--strict", chart },
      { cwd = prova.root, merge_stderr = true, timeout = "60s" })
    t:expect(r.code, r.stdout):equals(0)
  end)
end
```

```lua
-- proofs/ut/helm-unittest.prova.lua
prova.test("the charts' unit tests pass", function(t)
  junit.verify(t, {
    run = "helm unittest -t JUnit -o .prova/var/helm-unittest.xml charts/*",
    results = ".prova/var/helm-unittest.xml",
    cwd = prova.root,
  })
end)
```

## Unit tests with helm-unittest

helm-unittest suites live in each chart's `tests/` directory. Each case becomes one JUnit case in
the prova account.

```yaml
# charts/hello/tests/deployment_test.yaml
suite: deployment
templates:
  - templates/deployment.yaml
tests:
  - it: uses the image tag from values
    set:
      image.tag: "1.2.3"
    asserts:
      - equal:
          path: spec.template.spec.containers[0].image
          value: nginx:1.2.3
  - it: runs one replica by default
    asserts:
      - equal:
          path: spec.replicas
          value: 1
```

- `-t JUnit` matters. helm-unittest writes XUnit by default.
- helm-unittest writes `Failed` as the JUnit failure message, so the red report names the failed
  case without the assertion detail. Run `helm unittest charts/hello` or open
  `.prova/var/helm-unittest.xml` for the expected and actual values.
- Without the plugin, `helm unittest` fails and writes no XML, and `junit.verify` fails on zero
  cases.

## Installing into a real cluster

`helm template` and `helm lint` don't send anything to an API server, so they miss what only the
server rejects. A string in `replicas` renders and lints clean, and fails on install:
`.spec.replicas: expected numeric (int or float), got string`.

The install proof holds one kind cluster per file and runs a three-step flow. A failed step skips
the steps after it.

```lua
-- proofs/cluster/install.prova.lua
local kind = require("kind")

-- One cluster per file: creating one takes about 30 seconds.
local cluster = prova.fixture("cluster", Scope.File, function(ctx)
  return kind.cluster(ctx)
end)

local RELEASE = "hello"
local SELECTOR = "app.kubernetes.io/instance=" .. RELEASE

prova.flow("charts/hello installs, serves and uninstalls cleanly", {}, function(flow)
  flow:step("helm install is admitted and the release serves HTTP", function(t)
    local c = t:use(cluster)
    c:helm({ "install", RELEASE, "charts/hello", "--wait", "--timeout", "300s" },
      { cwd = prova.root })
    local url = c:port_forward("svc/" .. RELEASE, 80)
    t:expect(http.get(url).status):equals(200)
  end)

  flow:step("helm uninstall removes the release", function(t)
    local c = t:use(cluster)
    c:helm({ "uninstall", RELEASE, "--wait", "--timeout", "300s" })
    -- helm doesn't wait for the pods of a deleted DaemonSet; kubectl does
    c:kubectl({ "wait", "--for=delete", "pod", "-l", SELECTOR, "--timeout=120s" })
  end)

  flow:step("no objects carry the release's instance label", function(t)
    local c = t:use(cluster)
    local left = c:kubectl({ "get", "all", "-l", SELECTOR, "-o", "name" })
    t:expect(left, "objects left behind:\n" .. left):equals("")
  end)
end)
```

:::note[prova-kind v1.1 and later]
`c:helm(argv, opts)` is new in prova-kind v1.1. It runs `helm` with the cluster's `--kubeconfig`
and `--kube-context` pinned, so a proof can never install into the cluster your shell points at.
It returns stdout and fails the step with helm's stderr. `c:try_helm` returns the raw result
instead, for when a non-zero exit is the expected answer.
:::

- The cluster is created on first use and deleted when the file finishes, also when a step fails.
- The release is named `hello` so the chart's resources are named `hello`. Replace `RELEASE`, the
  chart path and the service port with your own.
- The third step catches resources the uninstall leaves behind. A Service annotated
  `helm.sh/resource-policy: keep` fails it with `objects left behind: service/hello`.
- The kind node pulls the chart's images, so the cluster needs network access. Load a locally built
  image with `c:load_image("my-app:test")` before the install.

## What a failure looks like

| Planted defect | The red report |
|---|---|
| an `{{ if }}` with no `{{ end }}` | `parse error at (hello/templates/service.yaml:17): unexpected EOF` (render and lint) |
| a wrong expected value in a unit test | `deployment#runs one replica by default — Failed` |
| `replicaCount: two` | the install step: `.spec.replicas: expected numeric (int or float), got string` |
| `helm.sh/resource-policy: keep` on the Service | `objects left behind: service/hello` |

## Notes

- Each `shell.run` proof checks `r.code` with the tool's output as the label, so a failure shows
  helm's own message. `check = true` also fails the proof, but it adds a Lua stack trace.
- Tool output goes to `.prova/var/`, which ignores itself in git. Nothing new goes in
  `.gitignore`.

## Standards

The [p6m standards package](../guides/adopt-a-standards-package.md) applies only its `repo` and
`prova-suite` profiles to a Helm repository: README, `.gitignore`, the manifest, the prova version
floor, retired keys, proof naming, pinned dependencies and the CI profile. None of its rules look at
the charts. A Helm profile is proposed in
[prova-project-standards#1](https://github.com/p6m-run/prova-project-standards/issues/1).

## Next

- [Official Packages](../packages/official-packages.md): prova-kind and the other topology
  packages.
- [Deputed Verifiers](../quality/deputed-verifiers.md): how `junit.verify` reads a tool's verdict.
