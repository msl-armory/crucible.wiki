Every command-line flag crucible accepts, with the behavior and the exit code on misuse.

## Flag summary

| Flag | Effect |
|---|---|
| `--filter <regex>` | Run only tests whose function name matches the regex. Also accepts `--filter=<regex>`. |
| `--list` | Enumerate discovered tests without running them. Honors `--filter`. |
| `-v`, `--verbose` | On a passing test that called `run`, also dump the captured `$status` / `$stdout` / `$stderr`. |
| `--ascii` | Use ASCII markers (`ok` / `FAIL` / `skip`) instead of `✓` / `✗` / `↷`. Equivalent to `CRUCIBLE_ASCII=1`. |
| `--version` | Print version and exit. |
| `-h`, `--help` | Show built-in help and exit. |
| `--` | End of flags; everything after is treated as a path argument. |

## `--filter <regex>`

```bash
bash crucible.sh --filter 'rename|delete'
bash crucible.sh --filter=greet_success
```

- Matched with bash `[[ =~ ]]` against the test function name.
- An invalid regex exits with code 2.
- A valid regex that matches zero tests across all discovered files exits with code 2 — this is almost always a typo in CI, and crucible surfaces it loudly rather than silently passing.
- The flag accepts both `--filter <regex>` and `--filter=<regex>`. An empty value (`--filter ''` or `--filter=`) exits with code 2.

## `--list`

```bash
bash crucible.sh --list
bash crucible.sh --list --filter greet
```

Prints each discovered test file followed by its test functions, one per line. Honors `--filter` — handy for previewing what a filter would match before running.

## `-v`, `--verbose`

```bash
bash crucible.sh -v tests/
```

Failing tests already dump `$status` / `$stdout` / `$stderr` automatically. `--verbose` extends that dump to passing tests that called `run`. Useful when you want to eyeball what a passing run produced.

## `--ascii`

```bash
bash crucible.sh --ascii tests/
CRUCIBLE_ASCII=1 bash crucible.sh tests/
```

Replaces the Unicode markers with their ASCII counterparts:

| Default | `--ascii` |
|---|---|
| `✓` | `ok` |
| `✗` | `FAIL` |
| `↷` | `skip` |

Use on consoles that don't render UTF-8 (some Windows terminals, some CI log viewers).

## `--version` / `--help`

```bash
bash crucible.sh --version    # prints: crucible 0.1.0
bash crucible.sh --help       # prints the built-in help and exits
```

Both exit with code 0.

## `--` (end-of-flags)

If you have a test file or directory whose name starts with `-`, separate it from the flags:

```bash
bash crucible.sh -v -- -weird-dir-name/
```

Everything after `--` is treated as a path argument.

## Unknown flags

Any unrecognized flag exits with code 2 and an error like:

```
crucible: unknown flag: --whatever
```

## See also

- [Exit codes](Exit-codes) — what each numeric code from crucible means.
- [Environment variables](Environment-variables) — `PROJECT_ROOT`, `NO_COLOR`, `CRUCIBLE_ASCII`.

## Source

- Flag parser: [`crucible.sh:598-635`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L598-L635)
- Help text: [`crucible.sh:558-591`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L558-L591)
