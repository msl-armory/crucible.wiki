Crucible's assertions all return non-zero on failure, which `set -e` translates into test failure. This page lists the assertions that operate on values directly. For the assertions that operate on captured `run` output, see [The run helper](The-run-helper).

## Argument order

Crucible follows xUnit conventions for equality and matcher conventions for substring/regex:

- Equality assertions (`assert_equal`, `assert_not_equal`) put `expected` first and `actual` second, matching xUnit.
- Matcher-style assertions (`assert_contains`, `assert_not_contains`, `assert_match`) put the value-under-test first and the matcher second — the order you'd read aloud: "assert this haystack contains needle", "assert this string matches regex".

## Equality

| Assertion | Behavior |
|---|---|
| `assert_equal <expected> <actual> [msg]` | String equality. |
| `assert_not_equal <unexpected> <actual> [msg]` | Negation of the above. |

```bash
test_addition() {
    local out
    out=$(calculator 2 + 3)
    assert_equal 5 "$out"
}
```

For multi-line operands, the failure dump uses an indented block format instead of the inline `%q` shorthand, so newlines stay readable.

## Substring and regex

| Assertion | Behavior |
|---|---|
| `assert_contains <haystack> <needle> [msg]` | `$haystack` contains `$needle` as a substring. |
| `assert_not_contains <haystack> <needle> [msg]` | Negation. |
| `assert_match <string> <regex> [msg]` | `$string` matches `$regex` using bash `[[ =~ ]]`. |

```bash
test_error_mentions_path() {
    local err
    err=$(my_tool --bad 2>&1) || true
    assert_contains "$err" "no such file"
}

test_log_line_well_formed() {
    assert_match "$line" '^\[[0-9-]+ [0-9:]+\] [A-Z]+: '
}
```

## Empty / non-empty

| Assertion | Behavior |
|---|---|
| `assert_empty <string> [msg]` | `$string` is the empty string. |
| `assert_not_empty <string> [msg]` | `$string` has at least one character. |

## Command outcome

| Assertion | Behavior |
|---|---|
| `assert_true <cmd...>` | The command must exit 0. |
| `assert_false <cmd...>` | The command must exit non-zero. |

These run the command directly without `run`'s capture machinery — use them when you only care whether the command succeeded, not what it printed.

```bash
test_config_valid() {
    assert_true validate_config "$CONFIG_FILE"
}
```

## File existence

| Assertion | Behavior |
|---|---|
| `assert_file_exists <path> [msg]` | `[ -e "$path" ]`. Matches files, directories, and symlinks to either. |
| `assert_file_not_exists <path> [msg]` | Negation. |

## Failure output

Every assertion's failure message includes the optional `[msg]` argument when supplied. The two block-dumped assertions — `assert_equal` with multi-line operands and `assert_contains` / `assert_not_contains` — also dump the `actual` value indented underneath, so you can see what the test saw without adding diagnostic `echo`s.

## Source

- Basic assertions: [`crucible.sh:236-335`](https://github.com/marklauter/crucible/blob/main/crucible.sh#L236-L335)
- Run-aware assertions live separately — see [The run helper](The-run-helper).
