---
sidebar_position: 5
---

# Java and Kotlin

Java and Kotlin are at the Recipes level: there is no JVM archetype yet. Start from
`prova init project` and copy in the build plugins, manifest block and proof files on this page.

## Set up

This page uses Maven. Every check runs as a Maven goal, so the plugin versions pinned in `pom.xml`
are the ones that run, locally and in CI.

```shell
prova init project
```

Add the plugins below to `pom.xml`, then record the coverage floor once and commit it:

```shell
prova run coverage --update-baseline    # reports red while it writes the floor
```

- The recipes were verified with Java 21 and Maven 3.9.
- The plugins come from Maven Central on first use. Nothing else needs installing.
- `[profiles.ci] must_run` lists `java` and `mvn`, so a CI runner without them fails the run
  instead of skipping every proof.

```xml
<!-- pom.xml -->
<build>
  <plugins>
    <plugin>
      <artifactId>maven-compiler-plugin</artifactId>
      <version>3.13.0</version>
      <configuration>
        <compilerArgs>
          <arg>-Xlint:all</arg>
        </compilerArgs>
        <failOnWarning>true</failOnWarning>
      </configuration>
    </plugin>
    <plugin>
      <artifactId>maven-surefire-plugin</artifactId>
      <version>3.5.2</version>
    </plugin>
    <plugin>
      <groupId>org.jacoco</groupId>
      <artifactId>jacoco-maven-plugin</artifactId>
      <version>0.8.12</version>
      <executions>
        <execution>
          <goals><goal>prepare-agent</goal></goals>
        </execution>
        <execution>
          <id>report</id>
          <phase>test</phase>
          <goals><goal>report</goal></goals>
        </execution>
      </executions>
    </plugin>
    <plugin>
      <artifactId>maven-pmd-plugin</artifactId>
      <version>3.26.0</version>
      <configuration>
        <format>net.sourceforge.pmd.renderers.SarifRenderer</format>
        <printFailingErrors>true</printFailingErrors>
      </configuration>
    </plugin>
    <plugin>
      <groupId>com.diffplug.spotless</groupId>
      <artifactId>spotless-maven-plugin</artifactId>
      <version>2.44.4</version>
      <configuration>
        <java>
          <googleJavaFormat/>
        </java>
      </configuration>
    </plugin>
  </plugins>
</build>
```

- `failOnWarning` with `-Xlint:all` is javac's `-Werror`: any lint warning fails the build.
- The JaCoCo `report` goal is bound to the `test` phase, so `mvn test` writes
  `target/site/jacoco/jacoco.csv`.
- `SarifRenderer` makes `mvn pmd:pmd` write `target/pmd.sarif.json`. The plugin's default ruleset
  applies.
- Spotless checks formatting against google-java-format. `mvn spotless:apply` fixes it.

## What each lane proves

| Lane | Check | Tool | Building block |
|---|---|---|---|
| `quality` | no javac lint warnings | `mvn clean test-compile` with `failOnWarning` | `shell.run` |
| `quality` | no PMD findings at warning or above | `mvn pmd:pmd` | `sarif.verify` |
| `quality` | the code is formatted | `mvn spotless:check` | `shell.run` |
| `ut` | the JUnit tests pass, case by case | `mvn test` (Surefire) | `junit.verify` |
| `coverage` | line coverage doesn't drop | JaCoCo | `measure.ratchet` |

## The manifest

Add these profiles to `.prova/prova.toml`. The `[profiles.ci]` block replaces the one
`prova init project` rendered.

```toml
[profiles.quality]
description = "compiler warnings, PMD and formatting"
proofs      = ["quality"]
switches    = ["quality"]

[profiles.ut]
description = "the JUnit suite, adopted case by case"
proofs      = ["ut"]
switches    = ["ut"]

[profiles.coverage]
description = "JaCoCo line coverage, ratcheted"
proofs      = ["coverage"]
switches    = ["coverage"]

[profiles.all]
description = "the pre-push sweep: every black-box proof plus the ut and quality legs"
switches    = ["ut", "quality"]

[profiles.ci]
must_run = ["java", "mvn"]
```

## The proofs

Each lane directory has a `suite.lua` that puts the whole directory behind its switch, so a bare
`prova` never runs Maven.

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
-- proofs/quality/maven.prova.lua
local mvn = { requires = { "mvn" }, locks = { prova.writes("maven") } }

prova.test("the code compiles with no javac warnings", mvn, function(t)
  -- failOnWarning in the pom turns any -Xlint warning into a failed build.
  -- clean forces a full recompile, so warnings in unchanged files are seen.
  shell.run("mvn -B -ntp clean test-compile", { cwd = prova.root, check = true })
end)

prova.test("PMD finds nothing", mvn, function(t)
  sarif.verify(t, {
    run     = "mvn -B -q pmd:pmd",
    results = "target/pmd.sarif.json",
    cwd     = prova.root,
    level   = "warning",
    max     = 0,
  })
end)

prova.test("the code is formatted", mvn, function(t)
  shell.run("mvn -B -q spotless:check", { cwd = prova.root, check = true })
end)
```

```lua
-- proofs/ut/junit.prova.lua
prova.test("the JUnit suite passes", {
  requires = { "mvn" }, locks = { prova.writes("maven") },
}, function(t)
  junit.verify(t, {
    run     = "mvn -B -q test",
    results = "target/surefire-reports/TEST-*.xml",
    cwd     = prova.root,
  })
end)
```

```lua
-- proofs/coverage/jacoco.prova.lua
prova.test("line coverage does not drop", {
  requires = { "mvn" }, locks = { prova.writes("maven") },
}, function(t)
  -- The jacoco report goal is bound to the test phase in the pom.
  shell.run("mvn -B -q clean test", { cwd = prova.root, check = true })

  -- Sum LINE_MISSED (column 8) and LINE_COVERED (column 9) over every class.
  local csv = fs.read(prova.root .. "/target/site/jacoco/jacoco.csv")
  local missed, covered = 0, 0
  for line in csv:gmatch("[^\n]+") do
    local cols = {}
    for col in line:gmatch("[^,]+") do cols[#cols + 1] = col end
    if tonumber(cols[8]) then
      missed  = missed + tonumber(cols[8])
      covered = covered + tonumber(cols[9])
    end
  end
  t:expect(covered > 0, "jacoco recorded no covered lines"):is_true()

  local pct = math.floor(covered * 1000 / (missed + covered)) / 10
  measure.ratchet(t, "jvm.coverage.lines", pct, {
    set = "quality", direction = "higher_is_better",
  })
end)
```

## Notes

- **The compile check drops `-q`.** Maven's quiet mode hides `[WARNING]` lines, so a failure would
  say only "warnings found and -Werror specified". Without `-q`, the tail of the output names each
  warning with its file, line and column.
- **One Maven at a time.** Every proof holds `prova.writes("maven")`, because they share `target/`
  and two of them run `clean`. `prova run all` then runs them one after another instead of
  deleting each other's output. See `prova learn locks`.
- **PMD skips some names.** Its `UnusedLocalVariable` rule ignores a variable named `unused`. Plant
  a different name when you prove the check can fail.
- **Multi-module builds.** Surefire and JaCoCo write per module. Widen the globs to
  `**/target/surefire-reports/TEST-*.xml` and read every module's `jacoco.csv` with `fs.glob`, or
  aggregate with JaCoCo's `report-aggregate` goal.

### Gradle

The same building blocks apply. These equivalents were not verified for this page:

| Check | Gradle |
|---|---|
| warnings as errors | `options.compilerArgs += ["-Xlint:all", "-Werror"]` on `JavaCompile` |
| JUnit XML | `./gradlew test`, results in `build/test-results/test/TEST-*.xml` |
| coverage | the `jacoco` plugin with `csv.required = true` on `jacocoTestReport` |
| formatting | `./gradlew spotlessCheck` |

### Kotlin

The same four building blocks apply to Kotlin. A Kotlin recipe (`kotlin-maven-plugin`, ktlint or
detekt with SARIF) has not been verified for this page yet.

## Standards

The [p6m standards package](../guides/adopt-a-standards-package.md) applies only its `repo` and
`prova-suite` profiles to a JVM project: README, `.gitignore`, the manifest, the prova version
floor, retired keys, proof naming, pinned dependencies and the CI profile. None of its rules look
at the Java or Kotlin code. There is no JVM profile yet.

## Next

- [Ratchets](../quality/ratchets.md): goals and deadlines for raising the coverage floor.
- [Deputed Verifiers](../quality/deputed-verifiers.md): how `junit.verify` and `sarif.verify` read
  a tool's verdict.
