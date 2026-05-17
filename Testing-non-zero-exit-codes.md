**Scenario:** you want to assert that a tool fails — `exit 1` on a missing argument, `exit 2` on a bad flag, `exit 64` because that's what the spec says.

## The basic pattern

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

## The trap: `run exit N` kills the test

`exit` is a bash builtin. When you write `run exit 3`, bash invokes the builtin in the current shell — and the current shell *is* the test subshell. So the test exits with status 3 before any assertion runs:

```bash
# Wrong — exits the test subshell with status 3.
run exit 3
assert_status 3    # never reached
```

Wrap the exit in a child shell so `run` has a real subprocess to capture:

```bash
# Right — bash -c spawns a child that exits 3, captured by run.
run bash -c "exit 3"
assert_status 3
```

This applies any time the "command" you want to capture is a bash builtin or shell keyword. See [Gotchas](Gotchas) for the full list (pipelines, aliases, etc.).

## Don't use `exit 77` from a test body

77 is reserved for [`skip`](Flow-control). A test that ends with `exit 77` will be reported as skipped rather than failed. This only applies to exit codes from the test subshell itself — if a script you invoke through `run` happens to `exit 77`, `run` captures it in `$status` like any other code:

```bash
# Fine — 77 captured into $status because it came from a subprocess.
test_returns_77() {
    run bash -c "exit 77"
    assert_status 77
}
```

## Asserting on the stderr that accompanies a failure

A real failure usually has a message. Pin both:

```bash
test_missing_file_explains_why() {
    run "$MYTOOL" --input nonexistent.txt
    assert_status 1
    assert_stderr_contains "no such file: nonexistent.txt"
}
```

See [Asserting on stderr](Asserting-on-stderr) for why this is `assert_stderr_contains` and not `assert_output_contains`.

## See also

- [The run helper](The-run-helper) — `$status` and the run-aware assertions.
- [Gotchas](Gotchas) — other things that bite in `run`.
- [Exit codes](Exit-codes) — what crucible itself returns.
