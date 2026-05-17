Crucible has two flow-control primitives for tests that don't fit pass/fail: `skip` for tests that aren't applicable in the current environment, and `fail` for explicit failures.

## `skip [reason]`

Marks the current test as skipped and stops it. The runner prints a yellow `↷` (or `skip` under `--ascii`) and shows the optional reason inline:

```bash
test_docker_integration() {
    command -v docker >/dev/null || skip "needs docker"
    run docker run --rm hello-world
    assert_success
}
```

Output:

```
  ↷ test_docker_integration — needs docker
```

Use `skip` to gate tests on optional dependencies — the test runner gets to skip and report rather than fail, and the count of "passed" stays honest.

### How it works

`skip` writes the reason to a file the runner reads, then calls `exit 77`. The runner treats exit code 77 from a test subshell as "skipped" rather than "failed."

This has two consequences worth knowing:

- 77 is reserved for skip from a test body — if a script you call via `run` happens to `exit 77`, that exit code is captured in `$status` like any other (no conflict, because `run` is just capturing a subprocess). But `exit 77` from a test function itself (or a helper called directly from one) will be interpreted as skip.
- `skip` cannot be called outside a test — the runner sets `_CRUCIBLE_SKIP_FILE` only inside test subshells; outside of one, `skip` refuses to exit and prints an error instead.

## `fail [msg]`

Explicit failure with an optional message:

```bash
test_unreachable_branch() {
    case "$mode" in
        a) run thing_a ;;
        b) run thing_b ;;
        *) fail "unexpected mode: $mode" ;;
    esac
    assert_success
}
```

Equivalent to `return 1` with a labeled failure header. Use it when you want the failure message to read as a deliberate "this should not happen" rather than as a failed assertion.

## Source

- `skip` implementation: [`crucible.sh:218-227`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L218-L227)
- `fail` implementation: [`crucible.sh:229-232`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L229-L232)
- The exit-77 handling in the runner: [`crucible.sh:539-546`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L539-L546)
