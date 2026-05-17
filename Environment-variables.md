Crucible reads three environment variables, two of which are also exported to tests.

| Variable | Purpose |
|---|---|
| `PROJECT_ROOT` | Exported to every test. Defaults to `git rev-parse --show-toplevel`, falling back to `$PWD` if the runner isn't inside a git repo. Use it for absolute paths to scripts under test, since tests run from a fresh tmpdir. |
| `NO_COLOR` | When set to any non-empty value, disables ANSI color output. Honored when stdout is a tty; if stdout is already not a tty, colors are off regardless. |
| `CRUCIBLE_ASCII` | When set to any non-empty value, uses ASCII markers (`ok` / `FAIL` / `skip`) instead of `✓` / `✗` / `↷`. Equivalent to `--ascii`. |

## `PROJECT_ROOT`

The most useful of the three. Tests run with `cwd` set to a fresh `mktemp -d`, so relative paths to scripts in your repo will not work. `PROJECT_ROOT` gives you a stable anchor:

```bash
GREET="$PROJECT_ROOT/bin/greet.sh"

test_greet_outputs_hello() {
    run "$GREET" world
    assert_success
    assert_stdout_eq "hello, world"
}
```

You can override `PROJECT_ROOT` by setting it before invoking crucible — for instance, to test scripts in a directory outside your git repo:

```bash
PROJECT_ROOT=/opt/some-other-place bash crucible.sh tests/
```

See [Fixtures and PROJECT_ROOT](Fixtures-and-PROJECT_ROOT) for usage patterns.

## `NO_COLOR`

Follows the [no-color.org](https://no-color.org/) convention. Crucible also auto-disables color when stdout isn't a tty, so CI logs come out plain by default. Set `NO_COLOR=1` explicitly when running locally with output piped to `less` or redirected to a file and you don't want the escape codes.

## `CRUCIBLE_ASCII`

```bash
CRUCIBLE_ASCII=1 bash crucible.sh tests/
```

Same effect as passing `--ascii`. The env-var form is convenient for setting once in a shell rc file or CI environment.

## Source

- `PROJECT_ROOT` initialization: [`crucible.sh:76-85`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L76-L85)
- `NO_COLOR` handling: [`crucible.sh:87-97`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L87-L97)
- `CRUCIBLE_ASCII` handling: [`crucible.sh:99-107`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L99-L107)
