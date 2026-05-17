Once you have `*_test.sh` files, the runner discovers and executes them. This page covers the invocation patterns and reading the output.

## The basic invocations

```bash
bash crucible.sh                       # discover *_test.sh under $PWD (recursive)
bash crucible.sh tests/                # discover under a specific directory
bash crucible.sh tests/greet_test.sh   # run a single file
bash crucible.sh tests/ examples/      # multiple paths
```

With no arguments, crucible walks `$PWD` for `*_test.sh`. With arguments, each must be an existing file or directory — a missing path exits with code 2.

See [Test file conventions](Test-file-conventions) for the discovery rules in detail.

## Filtering by test name

```bash
bash crucible.sh --filter rename
```

Runs only tests whose function name matches the regex. The pattern uses bash `[[ =~ ]]` semantics. An invalid regex exits with code 2; a valid regex that matches zero tests across all discovered files also exits with code 2 — that's almost always a typo in CI, and crucible surfaces it loudly rather than silently passing.

## Listing without running

```bash
bash crucible.sh --list
bash crucible.sh --list --filter greet
```

Enumerates the discovered tests without executing them. Honors `--filter`. Useful when you want to confirm what crucible *would* run before committing.

## Verbose mode

```bash
bash crucible.sh -v tests/
```

On a passing test that called [`run`](The-run-helper), `-v` also dumps the captured `$status`, `$stdout`, and `$stderr`. Failures dump these automatically; `-v` extends the dump to passes. Useful when you want to eyeball what a passing run produced.

## ASCII output

```bash
bash crucible.sh --ascii
```

Replaces the Unicode markers `✓` / `✗` / `↷` with `ok` / `FAIL` / `skip`. Equivalent to setting `CRUCIBLE_ASCII=1`. Use this on consoles without UTF-8 support (some CI logs, some Windows terminals).

## Reading the output

A passing run looks like this:

```
tests/greet_test.sh
  ✓ test_greet_success
  ✓ test_greet_missing_name_writes_usage_to_stderr

----
all passed: 2 passed
```

A failing run:

```
tests/greet_test.sh
  FAIL: stdout != expected
    expected:
      hello, world
    status: 0
    stdout:
      goodbye, world
    stderr: (empty)
  ✗ test_greet_success

----
FAILED: 1 failed, 1 passed
  - tests/greet_test.sh::test_greet_success
```

The summary lists each failure as `<file>::<test-function>`. To rerun a single failure, pass its function name (the part after `::`) to `--filter`:

```bash
bash crucible.sh --filter test_greet_success tests/
```

A skipped test shows the reason inline:

```
  ↷ test_needs_docker — needs docker
```

See [Flow control](Flow-control) for how `skip` works.

## Full flag and exit-code reference

- [CLI flags](CLI-flags) — every flag with examples.
- [Exit codes](Exit-codes) — what `$?` means after a run.
- [Environment variables](Environment-variables) — `PROJECT_ROOT`, `NO_COLOR`, `CRUCIBLE_ASCII`.
