**Scenario:** your tool writes diagnostics or errors to stderr, and you want to assert that the right message appears there — not on stdout, not in some combined blob.

## Reach for `assert_stderr_*`, not `assert_output_*`

After `run`, three families of assertions sit side by side:

| Family | Reads from | Use when |
|---|---|---|
| `assert_stdout_*` | `$stdout` only | You want to assert against the program's primary output. |
| `assert_stderr_*` | `$stderr` only | You want to assert against diagnostics, warnings, errors. |
| `assert_output_*` | `$output` (stdout + `\n` + stderr) | You genuinely don't care which stream produced the text. |

The trap: `assert_output_contains "error: not found"` *will pass* whether the error appeared on stderr or stdout. If the tool's contract is "errors go to stderr," reach for `assert_stderr_contains` instead.

## Pattern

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

## Asserting stderr is empty

`assert_stderr_empty` catches accidental stderr leakage — a `set -x` left in, an unhandled warning, a debug `>&2`:

```bash
test_clean_success() {
    run "$MYTOOL" --good
    assert_success
    assert_stderr_empty
}
```

Worth pairing with every `assert_success` against a tool whose contract is "silent on success."

## Per-line stderr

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

## See also

- [The run helper](The-run-helper) — what gets populated.
- [Gotchas](Gotchas) — the `$lines` is stdout-only note, plus other edge cases.
