This page walks through writing and running one test against a small script. By the end you'll have seen the file naming rules, the function naming rules, one assertion, and the runner's output.

## The script under test

Say you have a `bin/greet.sh` that prints `hello, NAME`:

```bash
#!/usr/bin/env bash
echo "hello, $1"
```

## Write a test file

Create `tests/greet_test.sh`. Two naming rules matter:

- The file ends in `_test.sh` — that's how the runner discovers it.
- The function starts with `test_` — that's how the runner discovers individual tests inside the file.

```bash
# tests/greet_test.sh
GREET="$PROJECT_ROOT/bin/greet.sh"

test_greet_writes_hello() {
    local out
    out=$("$GREET" world)
    assert_equal "hello, world" "$out"
}
```

`PROJECT_ROOT` is exported into every test by the runner — it points at your repo's git toplevel (or `$PWD` if you're not in a git repo). Use it for absolute paths to scripts under test, because each test runs with its cwd set to a fresh temp directory.

## Run it

```bash
bash crucible.sh tests/
```

You'll see:

```
tests/greet_test.sh
  ✓ test_greet_writes_hello

----
all passed: 1 passed
```

## Make it fail

Change the assertion to expect the wrong thing:

```bash
    assert_equal "goodbye, world" "$out"
```

Run again:

```
tests/greet_test.sh
  FAIL: expected goodbye,\ world, got hello,\ world
  ✗ test_greet_writes_hello

----
FAILED: 1 failed, 0 passed
  - tests/greet_test.sh::test_greet_writes_hello
```

The runner prints the failure inline, then a summary with the fully-qualified test name. To rerun just that test, pass its function name to `--filter`: `bash crucible.sh --filter test_greet_writes_hello tests/`.

## Use `run` to capture stdout, stderr, and exit code

`assert_equal` is fine when you only care about stdout and the script always succeeds. When you also need stderr or the exit code, use [`run`](The-run-helper):

```bash
test_greet_missing_name_writes_usage() {
    run "$GREET"
    assert_status 2
    assert_stdout_empty
    assert_stderr_contains "usage:"
}
```

`run` invokes the command without failing the test on a non-zero exit. It populates `$status`, `$stdout`, `$stderr`, and a few other variables that the `assert_status` / `assert_stdout_*` / `assert_stderr_*` family checks against.

## What's next

- Learn the discovery rules and command-line flags in [Running tests](Running-tests).
- See the full assertion catalog in [Assertions](Assertions).
- Understand `run` in depth in [The run helper](The-run-helper).

There's a more complete worked example in [`examples/greet_test.sh`](https://github.com/marklauter/crucible/blob/main/examples/greet_test.sh) in the source repo.
