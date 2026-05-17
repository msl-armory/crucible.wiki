Crucible is a single file you read in an afternoon. Keeping it that small is a deliberate choice — every feature carried is a feature debugged, documented, and held compatible. This page lists the capabilities crucible intentionally leaves out, and what to reach for instead.

## Serial execution

Tests run one at a time, in alphabetical order within a file, and files run in alphabetical order overall. This makes failures reproducible without seeds and makes the output trivial to read top to bottom — pass A, pass B, fail C is the line of reasoning, not a stream of interleaved events.

Per-test isolation already uses a fresh `mktemp -d` and a subshell, so parallel execution would be straightforward to layer on the day a test suite genuinely needs it. Until then, serial keeps the model predictable.

## Plain-text output

Crucible prints colored pass/fail markers, the failing assertion, and the captured stdout/stderr dump. No TAP, no JUnit XML, no machine-readable report format.

The line-oriented output reads well in CI logs, copies cleanly into chat or a bug report, and is easy to grep. For CI systems that demand structured test output, post-process the output or wrap the invocation — the surface area is small enough that this is a few lines of shell.

## Per-test fixtures, not per-file

`setup()` and `teardown()` run before and after each test. There is no `setup_file` / `teardown_file` hook for once-per-file fixtures.

Per-test isolation is the value proposition — a test that depends on a file-level mutable fixture has implicit ordering and implicit shared state, the two things crucible's subshell-per-test design exists to eliminate. When a fixture is expensive to build, build it once at the top of the file and copy it into each test's tmpdir in `setup()`:

```bash
FIXTURE_SRC="$PROJECT_ROOT/tests/fixtures/big-thing"

setup() {
    cp -r "$FIXTURE_SRC/." .
}
```

The copy is cheap; the freshness is guaranteed.

## No DSL

Crucible tests are plain bash functions. `bash -n` lints them, `set -x` debugs them, `grep` finds them. The runner is doing exactly what you'd write by hand to invoke a `test_*` function in a subshell with a tmpdir — no preprocessor, no rewriting, no surprise syntax.

If you want a more compact test-definition syntax with `@test "human readable name" { ... }` blocks, that's [bats](https://github.com/bats-core/bats-core) and it's well-built; crucible's "Why not bats" pitch on [Home](Home) explains the tradeoff.

## No interactive mode

No watch mode, no test selector UI, no REPL. `--filter` plus a fast suite is the loop crucible optimizes for. When you need to rerun one test repeatedly during debugging, your shell's history (`!!` or up-arrow) is the watch mode.

## What this list is for

This page exists so you don't waste an afternoon hunting for a feature that isn't there. If something on this list is a real blocker for your suite, the runner is one bash file — fork it and add what you need. If something is missing from this list that you expected to find, that's worth raising as an issue against the project.
