**Scenario:** a test needs a binary, network endpoint, or capability that isn't available in every environment. You want it to skip cleanly when the dependency is missing instead of failing.

## Pattern

Gate the test at its first line:

```bash
test_docker_integration() {
    command -v docker >/dev/null || skip "needs docker"

    run docker run --rm hello-world
    assert_success
    assert_stdout_contains "Hello from Docker!"
}
```

If `docker` isn't on PATH, the test prints `↷ test_docker_integration — needs docker` and the runner counts it as skipped, not failed. Exit code stays 0 (assuming the rest of the suite passes).

## Variations

### Gating on a binary

```bash
command -v jq >/dev/null || skip "needs jq"
```

### Gating on a file

```bash
[ -f /etc/secret.conf ] || skip "needs /etc/secret.conf"
```

### Gating on the OS

```bash
case "$OSTYPE" in
    linux*) ;;
    *) skip "linux only" ;;
esac
```

### Gating on an env var

```bash
[ -n "${INTEGRATION_TOKEN:-}" ] || skip "INTEGRATION_TOKEN not set"
```

A common application: integration tests that hit external services skip by default in local dev, and CI sets the env var to opt into them.

## Why first-line, not at the top of the file

Top-level code in a test file runs in the runner shell, not a test subshell — so calling `skip` outside a test won't work the way you might expect. (The runner explicitly refuses to let `skip` exit the parent shell.) Always put dependency checks inside the test function. See [Test file conventions](Test-file-conventions) for the "inert at top level" rule and [Flow control](Flow-control) for how `skip` works.

## In `setup()`

`skip` works in `setup()` as well — it stops the current test. Use this to gate every test in a file on the same dependency:

```bash
setup() {
    command -v terraform >/dev/null || skip "needs terraform"
    WORK_DIR=$(mktemp -d)
}

test_init() { ... }
test_plan() { ... }
test_apply() { ... }
```

Each test in the file goes through `setup`, so each gets skipped independently with the same reason.

## See also

- [Flow control](Flow-control) — `skip`'s contract and the exit-77 mechanism.
