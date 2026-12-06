![MSL Armory](https://raw.githubusercontent.com/msl-armory/crucible/main/images/msl.armory.small.png "MSL Armory")

# crucible

*Another weapon from the MSL Armory.*

Crucible is a single-file bash test runner. One script, no install step, no DSL — your tests are plain bash functions in `*_test.sh` files. Drop the script into a repo, name a function `test_something`, and run it.

```bash
bash crucible.sh tests/
```

## Where to go

- New here? Start with [Installation](Installation), then walk through [Your first test](Your-first-test).
- Writing tests now and need a signature? Jump into [Assertions](Assertions) or [The run helper](The-run-helper).
- Need a pattern for a specific scenario? Browse [Recipes](Recipes).

## Why not bats

[Bats](https://github.com/bats-core/bats-core) is the obvious choice. It works. Two things push some people elsewhere:

- Install step — bats has to be installed (`apt`, `brew`, `npm install -g bats`, or a vendored submodule). Crucible is one script — `curl` it in.
- DSL — bats tests use `@test "name" { ... }`, which is parsed and rewritten before execution. Crucible tests are real bash functions — `bash -n` lints them, `set -x` debugs them, and `grep` finds them like any other shell code.

Crucible keeps the parts of bats that earn their keep — file/function naming, per-test subshell isolation, lightweight assertions, first-class stdout/stderr capture via [`run`](The-run-helper) — and drops the DSL.
