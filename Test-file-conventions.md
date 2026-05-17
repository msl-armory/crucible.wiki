The runner relies on a handful of naming and structural conventions to discover and execute tests. Following them lets crucible find your tests without configuration.

## File naming

- Test files end in `_test.sh`. Discovery is a `find -name '*_test.sh' -type f`, sorted, so files run in alphabetical order.
- Filenames with newlines are not supported by discovery (`find` output is read line-by-line).

## Function naming

- Test functions start with `test_`. The runner collects them with `declare -F` and runs them in the alphabetical order bash returns — this is not configurable.
- Anything starting with `test_` will be run — a helper like `test_make_fixture` will be executed as a test. Name helpers without the prefix: `make_fixture`, `_make_fixture`.

## `setup` and `teardown`

If the file defines a function literally named `setup`, it runs before each test in that file. Same for `teardown` after each test.

```bash
setup() {
    DB_FILE=$(mktemp)
    init_schema "$DB_FILE"
}

teardown() {
    rm -f "$DB_FILE"
}

test_insert() { ... }
```

The runner clears any `test_*`, `setup`, and `teardown` definitions between files, so setups in one file don't leak into another.

There is no `setup_file` / `teardown_file`. Add per-file fixtures at the top of the file as variable assignments.

## Test isolation

Each test runs in a subshell with:

- `cwd` set to a fresh `mktemp -d`. The directory is deleted when the test ends.
- `set -e` active inside the test body — a failed assertion (which returns 1) aborts the test immediately.
- `PROJECT_ROOT` exported. See [Environment variables](Environment-variables).

The subshell means a test cannot pollute another test's environment, but also means anything you assign to a variable inside the test stays inside it.

## Top-level code must be inert

A test file is `source`d by the runner. Anything outside a function runs at source time, in the runner's shell — not in a test subshell. So:

- A stray `exit 1` at the top level terminates the entire runner.
- A long-running command at the top level blocks all of discovery.

Only function definitions and variable assignments belong outside functions. The runner does syntax-check files with `bash -n` before sourcing, which catches malformed files but not runtime side effects of top-level code.

```bash
# Fine — variable assignment, no execution.
GREET="$PROJECT_ROOT/bin/greet.sh"

# Fine — function definition.
test_greet() {
    run "$GREET" world
    assert_success
}

# Wrong — runs when the file is sourced, in the runner shell.
echo "loading tests..."
```

## `set -u` is not inherited

The runner does not enable `set -u` globally — that policy is yours to set per file or per test. If you want strict unset-variable checks, add `set -u` in `setup()` or at the start of each test.

## Background processes are not killed

Anything you start with `&` inside a test gets reparented when the test subshell exits — it keeps running. Clean it up in `teardown`:

```bash
setup() {
    long_running_server &
    SERVER_PID=$!
}

teardown() {
    kill "$SERVER_PID" 2>/dev/null || true
}
```

See [Gotchas](Gotchas) for the full list of edge cases.

## Source

- Discovery: [`crucible.sh:438`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L438-L448)
- Per-test subshell + tmpdir: [`crucible.sh:515-531`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L515-L531)
- Function reset between files: [`crucible.sh:452-457`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L452-L457)
