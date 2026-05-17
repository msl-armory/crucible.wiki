Crucible is a single bash script with no dependencies beyond bash 4 or later. Installing it means putting that one file somewhere your repo can find it.

## Drop it in your repo

The simplest approach — vendor the script directly:

```bash
curl -fsSL -o crucible.sh https://raw.githubusercontent.com/marklauter/crucible/main/crucible.sh
chmod +x crucible.sh
```

Commit `crucible.sh` alongside your code. Now anyone who clones the repo has the test runner without an install step.

## Check your bash version

Crucible uses bash 4+ idioms (`mapfile`, `[[ =~ ]]`, `declare -F`). Most Linux distributions ship bash 5; macOS still ships bash 3.2 by default, so on macOS install a newer bash via Homebrew (`brew install bash`) and invoke crucible with that:

```bash
/opt/homebrew/bin/bash crucible.sh tests/
```

Confirm what you have:

```bash
bash --version
```

## Verify the install

From the repo root:

```bash
bash crucible.sh --version
```

You should see `crucible 0.1.0` (or whatever version you pulled).

## What's next

- Write your first test in [Your first test](Your-first-test).
- Already have tests? See [Running tests](Running-tests) for the invocation patterns.
