**Scenario:** your tests need files — scripts under test, sample inputs, expected outputs. The tricky part is that each test runs from a fresh `mktemp -d`, so relative paths from your repo root don't work.

## `PROJECT_ROOT` is the anchor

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

## Use the tmpdir for writes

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

No need to `mktemp -d` yourself, no need to `rm -rf` at the end. The tmpdir lifecycle matches the test.

## Copying fixtures into the tmpdir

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

## `setup()` for shared fixture prep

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

Each test gets a fresh tmpdir, runs `setup`, then its body, then `teardown` if present. The copy in `setup` happens once per test, not once per file — which is the right granularity for isolation.

## Overriding `PROJECT_ROOT`

You can set `PROJECT_ROOT` before invoking crucible to point at a different tree:

```bash
PROJECT_ROOT=/opt/some-other-place bash crucible.sh tests/
```

Useful when testing scripts that live outside the repo your tests are in.

## See also

- [Test file conventions](Test-file-conventions) — subshell + tmpdir mechanics.
- [Environment variables](Environment-variables) — `PROJECT_ROOT` defaults.
- [Testing a CLI tool](Testing-a-CLI-tool) — the basic CLI test shape.
