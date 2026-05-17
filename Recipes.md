Crucible's surface is small enough that most real test files combine a few simple patterns. This page collects the patterns by scenario: jump to the section that matches what you're trying to do.

- [Testing a CLI tool](#testing-a-cli-tool)
- [Asserting on stderr](#asserting-on-stderr)
- [Skipping on missing dependencies](#skipping-on-missing-dependencies)
- [Testing non-zero exit codes](#testing-non-zero-exit-codes)
- [Fixtures and PROJECT_ROOT](#fixtures-and-project_root)

---

## Testing a CLI tool

**Scenario:** you have a command-line tool — a bash script, a binary, anything you can run from a shell — and you want to assert on its exit code, what it printed to stdout, and what it printed to stderr.

```bash
# tests/mytool_test.sh
MYTOOL="$PROJECT_ROOT/bin/mytool"

test_help_flag_prints_usage_to_stdout() {
    run "$MYTOOL" --help
    assert_success
    assert_stdout_contains "usage:"
    assert_stderr_empty
}

test_no_args_writes_usage_to_stderr_and_exits_2() {
    run "$MYTOOL"
    assert_status 2
    assert_stdout_empty
    assert_stderr_contains "usage:"
}

test_normal_invocation() {
    run "$MYTOOL" --name world
    assert_success
    assert_stdout_eq "hello, world"
}
```

Why this shape:

- `$PROJECT_ROOT` anchors the path — each test runs from a fresh `mktemp -d`, so a relative path like `bin/mytool` won't resolve. See [Environment variables](Environment-variables).
- `run` separates the streams — `assert_stdout_*` and `assert_stderr_*` check each independently. The hidden trap is using `assert_output_*` (which mashes them together) when you mean stdout — see the next recipe.
- One assertion per dimension — status, stdout, stderr. A typical CLI test asserts on at least two of the three; pinning all three fully captures the contract.
- Pair `assert_success` with `assert_stderr_empty` — a surprising number of "success" cases leak warnings to stderr, and asserting both catches that regression.

---

## Asserting on stderr

**Scenario:** your tool writes diagnostics or errors to stderr, and you want to assert that the right message appears there — not on stdout, not in some combined blob.

After `run`, three families of assertions sit side by side:

| Family | Reads from | Use when |
|---|---|---|
| `assert_stdout_*` | `$stdout` only | You want to assert against the program's primary output. |
| `assert_stderr_*` | `$stderr` only | You want to assert against diagnostics, warnings, errors. |
| `assert_output_*` | `$output` (stdout + `\n` + stderr) | You genuinely don't care which stream produced the text. |

The trap: `assert_output_contains "error: not found"` *will pass* whether the error appeared on stderr or stdout. If the tool's contract is "errors go to stderr," reach for `assert_stderr_contains` instead.

```bash
test_invalid_flag_complains_on_stderr() {
    run "$MYTOOL" --whatnow
    assert_failure
    assert_stdout_empty
    assert_stderr_contains "unknown flag: --whatnow"
}

test_warning_does_not_break_success() {
    run "$MYTOOL" --deprecated-flag
    assert_success
    assert_stdout_contains "result"
    assert_stderr_contains "warning: --deprecated-flag is deprecated"
}
```

The second test is the case where `assert_output_*` would have been wrong: success path, but a stderr warning that's part of the contract. Splitting the assertion across `assert_stdout_contains` and `assert_stderr_contains` documents the split intentionally.

### Per-line stderr

`$lines` reflects stdout only. To index stderr line-by-line, build your own array:

```bash
test_stderr_first_line() {
    run "$MYTOOL" --bad
    assert_failure
    local err_lines
    mapfile -t err_lines <<< "$stderr"
    assert_equal "error: file not found" "${err_lines[0]}"
}
```

---

## Skipping on missing dependencies

**Scenario:** a test needs a binary, network endpoint, or capability that isn't available in every environment. You want it to skip cleanly when the dependency is missing instead of failing.

Gate the test at its first line:

```bash
test_docker_integration() {
    command -v docker >/dev/null || skip "needs docker"

    run docker run --rm hello-world
    assert_success
    assert_stdout_contains "Hello from Docker!"
}
```

If `docker` isn't on PATH, the test prints `↷ test_docker_integration — needs docker` and the runner counts it as skipped, not failed. Exit code stays 0 (assuming the rest of the suite passes).

### Common variations

```bash
command -v jq >/dev/null || skip "needs jq"        # binary on PATH

[ -f /etc/secret.conf ] || skip "needs /etc/secret.conf"   # file exists

[ -n "${INTEGRATION_TOKEN:-}" ] || skip "INTEGRATION_TOKEN not set"   # env var set

case "$OSTYPE" in linux*) ;; *) skip "linux only" ;; esac   # OS gate
```

A common application: integration tests that hit external services skip by default in local dev, and CI sets the env var to opt into them.

### Gating in `setup()`

`skip` works in `setup()` as well — it stops the current test. Use this to gate every test in a file on the same dependency:

```bash
setup() {
    command -v terraform >/dev/null || skip "needs terraform"
    WORK_DIR=$(mktemp -d)
}

test_init() { ... }
test_plan() { ... }
test_apply() { ... }
```

Each test in the file goes through `setup`, so each gets skipped independently with the same reason.

Always put dependency checks inside the test or `setup()` — top-level code runs in the runner shell, not a test subshell, and `skip` refuses to exit there.

---

## Testing non-zero exit codes

**Scenario:** you want to assert that a tool fails — `exit 1` on a missing argument, `exit 2` on a bad flag, `exit 64` because that's what the spec says.

`run` captures exit codes without failing the test. Assert against `$status`:

```bash
test_missing_arg_exits_2() {
    run "$MYTOOL"
    assert_status 2
    assert_stderr_contains "usage:"
}

test_any_failure() {
    run "$MYTOOL" --bad
    assert_failure        # status != 0
}

test_explicit_success() {
    run "$MYTOOL" --good
    assert_success        # status == 0
}
```

Use `assert_status` when you care about the exact code (the spec says 2, or you're testing different error categories). Use `assert_failure` when you only care that something went wrong.

### The trap: `run exit N` kills the test

`exit` is a bash builtin. When you write `run exit 3`, bash invokes the builtin in the current shell — and the current shell *is* the test subshell. So the test exits with status 3 before any assertion runs:

```bash
# Wrong — exits the test subshell with status 3.
run exit 3
assert_status 3    # never reached

# Right — bash -c spawns a child that exits 3, captured by run.
run bash -c "exit 3"
assert_status 3
```

This applies any time the "command" you want to capture is a bash builtin or shell keyword. See [Gotchas](Gotchas) for the full list.

### Don't use `exit 77` from a test body

77 is reserved for [`skip`](Flow-control). A test that ends with `exit 77` will be reported as skipped rather than failed. This only applies to exit codes from the test subshell itself — if a script you invoke through `run` happens to `exit 77`, `run` captures it in `$status` like any other code.

---

## Fixtures and PROJECT_ROOT

**Scenario:** your tests need files — scripts under test, sample inputs, expected outputs. Each test runs from a fresh `mktemp -d`, so relative paths from your repo root don't work.

### `PROJECT_ROOT` is the anchor

Crucible exports `PROJECT_ROOT` into every test:

- If the runner was invoked inside a git repo, it's `git rev-parse --show-toplevel`.
- Otherwise it's the `$PWD` from which the runner was launched.

So `$PROJECT_ROOT/bin/mytool` always resolves to the same absolute path regardless of which tmpdir the test is running in.

```bash
MYTOOL="$PROJECT_ROOT/bin/mytool"
FIXTURES="$PROJECT_ROOT/tests/fixtures"

test_processes_sample_input() {
    run "$MYTOOL" --input "$FIXTURES/sample.json"
    assert_success
    assert_stdout_contains "processed"
}
```

The top-level `MYTOOL=` and `FIXTURES=` assignments are inert (they only set variables — see [Test file conventions](Test-file-conventions) on the inert-at-top-level rule). The expansion happens when the test function runs.

### Use the tmpdir for writes

Tests run with `cwd` set to their own tmpdir. Writes go there automatically — no cleanup needed, since the runner deletes the tmpdir when the test exits:

```bash
test_writes_output_file() {
    "$MYTOOL" --output result.txt
    assert_file_exists result.txt
    local content
    content=$(cat result.txt)
    assert_equal "hello" "$content"
}
```

### Copying fixtures into the tmpdir

When a tool mutates its input, copy the fixture in first so the original stays clean:

```bash
test_mutates_input() {
    cp "$FIXTURES/sample.json" input.json   # cp into tmpdir
    run "$MYTOOL" --in-place input.json
    assert_success

    local modified
    modified=$(cat input.json)
    assert_contains "$modified" "processed"
}
```

The copy lands in the test's tmpdir; the next test gets its own pristine copy if it needs one.

### `setup()` for shared fixture prep

When several tests in a file need the same setup steps, lift them into `setup()`:

```bash
setup() {
    cp -r "$FIXTURES/project/." .
    init_local_state
}

test_build() { ... }
test_lint() { ... }
test_format() { ... }
```

Each test gets a fresh tmpdir, runs `setup`, then its body, then `teardown` if present.

### Overriding `PROJECT_ROOT`

You can set `PROJECT_ROOT` before invoking crucible to point at a different tree:

```bash
PROJECT_ROOT=/opt/some-other-place bash crucible.sh tests/
```

Useful when testing scripts that live outside the repo your tests are in.
