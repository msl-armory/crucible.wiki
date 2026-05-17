`run` is crucible's mechanism for invoking a command without failing the test on a non-zero exit, capturing its stdout, stderr, and exit code as variables you can then assert against. It is the place crucible spends complexity — stdout and stderr are treated as separate, first-class streams.

## What `run` populates

```bash
run <cmd> [args...]
```

After `run` returns, these variables are set in the test:

| Variable | Contents |
|---|---|
| `$status` | The command's exit code. |
| `$stdout` | Captured stdout, with trailing newlines stripped. |
| `$stderr` | Captured stderr, with trailing newlines stripped. |
| `$output` | `$stdout` and `$stderr` joined by a newline when both are non-empty. Stream order is fixed — real-time interleaving is lost. |
| `$lines` | Zero-indexed bash array of stdout lines. |

`run` itself never causes the test to fail; assertions on these variables do.

```bash
test_greet_missing_name() {
    run "$GREET"
    assert_status 2
    assert_stdout_empty
    assert_stderr_contains "usage:"
}
```

## Run-aware assertions

These assertions read from the variables `run` populated. They must be called after a `run` in the same test — calling them before fails with a clear message.

### Status

| Assertion | Behavior |
|---|---|
| `assert_status <expected>` | `$status == <expected>`. |
| `assert_success` | `$status == 0`. |
| `assert_failure` | `$status != 0`. |

### Stdout

| Assertion | Behavior |
|---|---|
| `assert_stdout_eq <expected>` | Exact string equality. |
| `assert_stdout_contains <needle>` | Substring. |
| `assert_stdout_match <regex>` | Bash `[[ =~ ]]`. |
| `assert_stdout_empty` | `$stdout` is empty. |

### Stderr

| Assertion | Behavior |
|---|---|
| `assert_stderr_eq <expected>` | |
| `assert_stderr_contains <needle>` | |
| `assert_stderr_match <regex>` | |
| `assert_stderr_empty` | |

### Combined stream

| Assertion | Behavior |
|---|---|
| `assert_output_eq <expected>` | Against `$output` (stdout + `\n` + stderr when both populated). |
| `assert_output_contains <needle>` | |
| `assert_output_match <regex>` | |
| `assert_output_empty` | |

`assert_output_*` is for cases where you don't care which stream produced the text. When you do care, reach for `assert_stdout_*` or `assert_stderr_*` — see [Asserting on stderr](Asserting-on-stderr).

### Per-line indexing

| Assertion | Behavior |
|---|---|
| `assert_line <n> <expected>` | `${lines[n]}` equals `<expected>`. Negative indices count from the end. Out-of-range indices yield `""`. |

```bash
test_three_lines() {
    run bash -c 'printf "a\nb\nc\n"'
    assert_line 0 "a"
    assert_line 1 "b"
    assert_line -1 "c"
}
```

## Failure dumps come free

When a run-aware assertion fails, the captured status, stdout, and stderr are printed automatically:

```
  FAIL: stdout != expected
    expected:
      hello, world
    status: 0
    stdout:
      goodbye, world
    stderr: (empty)
  ✗ test_greet
```

No need to add diagnostic `echo`s. The same dump fires on `assert_status` / `assert_success` / `assert_failure` failures and on every `assert_stdout_*` / `assert_stderr_*` / `assert_output_*` / `assert_line` failure.

## Constraints

`run` is a regular bash function, which limits what it can execute:

- No pipelines or shell keywords — `run echo foo | grep f` parses as `(run echo foo) | grep f`, so only `echo foo` is captured. Wrap shell syntax in `bash -c`:
  ```bash
  run bash -c 'echo foo | grep f'
  ```
- `run exit N` kills the test — `exit` is a builtin and runs in the test subshell, terminating it before assertions execute. Use `run bash -c "exit $N"` instead. See [Testing non-zero exit codes](Testing-non-zero-exit-codes).
- Aliases do not expand (bash disables alias expansion in non-interactive shells).
- NUL bytes are dropped — bash command substitution discards NUL bytes. To test a tool emitting binary data, redirect the tool's output to a file and inspect the file directly.

More edge cases — including nested `run` and `lines` for stderr — live in [Gotchas](Gotchas).

## Source

- `run` implementation: [`crucible.sh:119-152`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L119-L152)
- Run-aware assertions: [`crucible.sh:337-434`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L337-L434)
