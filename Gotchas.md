Edge cases you'll eventually hit when writing crucible tests, collected in one place so you can read or grep through them before debugging.

## With `run`

### Pipelines and shell keywords don't work directly

`run` is a regular bash function. Pipelines and shell keywords are parsed at a higher level than function arguments:

```bash
run echo foo | grep f       # parses as (run echo foo) | grep f
run if true; then x; fi     # syntax error
```

Wrap shell syntax in `bash -c`:

```bash
run bash -c 'echo foo | grep f'
```

### `run exit N` kills the test

`exit` is a bash builtin that exits the current shell — and the current shell during a test *is* the test subshell. So `run exit 3` terminates the test before any assertion runs.

```bash
# Wrong — exits the test.
run exit 3
assert_status 3   # never reached

# Right — spawns a subshell that exits 3, captured by run.
run bash -c "exit 3"
assert_status 3
```

See [Testing non-zero exit codes](Recipes#testing-non-zero-exit-codes).

### Aliases do not expand

Bash disables alias expansion in non-interactive shells, and crucible runs non-interactively. Define a function instead, or invoke the underlying command directly.

### NUL bytes in captured output are dropped

Bash command substitution (`$(cat …)`) discards NUL bytes. Crucible's `run` captures stdout and stderr via command substitution, so binary data with embedded NULs gets truncated. To test a tool emitting binary data, redirect the tool's output to a file and inspect the file directly:

```bash
test_binary_output() {
    "$BIN" --raw > out.bin
    assert_file_exists out.bin
    local size
    size=$(wc -c < out.bin)
    assert_equal 1024 "$size"
}
```

### `$lines` only reflects stdout

`$lines` is built from `$stdout`. If you want an array of stderr lines, build it yourself:

```bash
run my_tool
local err_lines
mapfile -t err_lines <<< "$stderr"
```

### Nested `run` overwrites the outer capture

Calling `run` inside a helper that was itself invoked from a `run` is allowed but rarely useful. Once the outer `run` returns, `$status` / `$stdout` / `$stderr` reflect the outer command — the inner captures are visible only inside the helper, before the outer `run` overwrites them.

## With tests

### Anything starting with `test_` will be run

Discovery uses `declare -F` and matches every function whose name starts with `test_`. A helper like `test_make_fixture` will be executed as a test and likely fail. Name helpers without the prefix: `make_fixture`, `_make_fixture`.

### Exit code 77 is reserved for `skip`

If a script you invoke via `run` happens to `exit 77`, that's fine — `run` captures it in `$status` like any other exit code, no conflict. But `exit 77` from a test body (or from a helper called *directly* from a test body, not through `run`) will be interpreted by the runner as a skip, because that exit code propagates out of the test subshell.

See [Flow control](Flow-control) for how `skip` uses 77.

### Background processes are not killed

A test subshell exiting does not kill processes the test started with `&`. Anything you backgrounded gets reparented and keeps running. Clean up in `teardown`:

```bash
setup() {
    long_running_server &
    SERVER_PID=$!
}

teardown() {
    kill "$SERVER_PID" 2>/dev/null || true
}
```

### Top-level code runs in the runner shell

Test files are `source`d. Anything outside a function runs at source time, in the runner shell — not in a test subshell. A stray `exit N` at the top level terminates the entire runner. See [Test file conventions](Test-file-conventions) for the "inert at top level" rule.

### Filenames with newlines are not supported

Discovery reads `find` output line-by-line, so a `*_test.sh` file whose name contains a newline will be split into pieces. If you control the repo, this is unlikely to happen; if you don't, rename the file.

### `set -u` is not inherited

The runner does not enable `set -u` globally — it would poison test files written without it in mind. If you want strict unset-variable checks, add `set -u` in `setup()` or at the top of each test.

## See also

- [The run helper](The-run-helper) — `run`'s contract.
- [Test file conventions](Test-file-conventions) — naming and structure rules.
- [Flow control](Flow-control) — `skip` and `fail`.
