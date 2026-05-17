Crucible exits with one of three codes. Use them to wire crucible into CI or other scripts.

| Code | Meaning |
|---|---|
| 0 | All selected tests passed, or no test files were discovered. |
| 1 | One or more tests failed. File-level failures (syntax errors in a test file) count as failures. |
| 2 | Misuse — unknown flag, missing path argument, invalid `--filter` regex, or `--filter` matched zero tests. |

## When you get 0

```bash
bash crucible.sh tests/
# all selected tests passed
echo $?   # 0
```

Skipped tests do not affect the exit code. A run where every test was skipped still exits 0.

If discovery finds no test files at all, crucible prints `no tests found` and exits 0 — the "I'm a fresh repo with no tests yet" case, so it doesn't break your CI on day one. A `--filter` that matches zero tests across files that *were* discovered is a different case — see Exit 2 below.

## When you get 1

Any failing test produces exit 1. The summary line lists each failure as `<file>::<test-function>`:

```
FAILED: 2 failed, 5 passed
  - tests/api_test.sh::test_login
  - tests/api_test.sh::test_logout
```

A syntax error in a test file is also a failure:

```
  FAIL (syntax error)
    tests/broken_test.sh: line 5: unexpected token
```

The runner syntax-checks every test file with `bash -n` before sourcing it. Without this check, a syntax error would silently produce "0 passed" and exit 0 — masking broken test files in CI.

## When you get 2

Exit 2 means crucible itself was called wrong:

- Unknown flag — `crucible: unknown flag: --foo`
- Missing path — `crucible: not found: tests/typo/`
- `--filter` with no value — `crucible: --filter requires a regex argument`
- Invalid regex passed to `--filter` — `crucible: invalid --filter regex: [abc`
- `--filter` matched zero tests — `no tests matched filter: nonexistent`

The zero-match case is the one to know about: it deliberately exits non-zero because a filter that matches nothing in CI is almost always a typo, and crucible would rather you see the failure than silently report "0 passed."

## Source

- Exit logic: [`crucible.sh:698-711`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L698-L711)
- The zero-match filter check: [`crucible.sh:691-695`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L691-L695)
- Syntax-check before sourcing: [`crucible.sh:497-505`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L497-L505)
