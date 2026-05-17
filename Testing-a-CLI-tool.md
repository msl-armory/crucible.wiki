**Scenario:** you have a command-line tool — a bash script, a binary, anything you can run from a shell — and you want to assert on its exit code, what it printed to stdout, and what it printed to stderr.

## Pattern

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

## Why this shape

- `$PROJECT_ROOT` anchors the path — each test runs from a fresh `mktemp -d`, so a relative path like `bin/mytool` won't resolve. See [Environment variables](Environment-variables).
- `run` separates the streams — `assert_stdout_*` and `assert_stderr_*` check each independently. The hidden trap is using `assert_output_*` (which mashes them together) when you mean stdout — see [Asserting on stderr](Asserting-on-stderr).
- One assertion per dimension — status, stdout, stderr. A typical CLI test asserts on at least two of the three; pinning all three fully captures the contract.
- Pair `assert_success` with `assert_stderr_empty` — a surprising number of "success" cases leak warnings to stderr, and asserting both catches that regression.

## Worked example in the repo

The example tests under [`examples/greet_test.sh`](https://github.com/marklauter/crucible/blob/main/examples/greet_test.sh) follow exactly this shape against a tiny `greet.sh` — read it end to end to see the pattern in context.

## See also

- [The run helper](The-run-helper) — what `run` populates.
- [Testing non-zero exit codes](Testing-non-zero-exit-codes) — for tools you expect to fail.
- [Fixtures and PROJECT_ROOT](Fixtures-and-PROJECT_ROOT) — when the tool needs input files.
