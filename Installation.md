Crucible is a single bash script with no dependencies beyond bash 4 or later. Installing it means putting that one file somewhere your repo can find it.

## Drop it in your repo

The simplest approach — vendor the script directly:

```bash
curl -fsSL -o crucible.sh https://raw.githubusercontent.com/msl-armory/crucible/main/crucible.sh
chmod +x crucible.sh
```

Commit the script alongside your code. Now anyone who clones the repo has the test runner without an install step.

If you prefer not to vendor, you can put it on your `PATH` instead — `/usr/local/bin/crucible.sh` is a common spot. Either way, the runner is just one file you copy in.

## Per-platform bash

Crucible uses bash 4+ idioms (`mapfile`, `[[ =~ ]]`, `declare -F`). Confirm your bash version with:

```bash
bash --version
```

### Linux

Every modern distribution ships bash 5 as the default shell. No setup needed.

```bash
bash crucible.sh tests/
```

### macOS

Apple still ships bash 3.2 as `/bin/bash` for licensing reasons. Install a modern bash via Homebrew and invoke crucible with that interpreter:

```bash
brew install bash
/opt/homebrew/bin/bash crucible.sh tests/
```

On Intel Macs the Homebrew bash lives at `/usr/local/bin/bash` instead.

### Windows

Two paths work:

- **WSL** (Windows Subsystem for Linux) — install a Linux distribution from the Microsoft Store, open its shell, and run `bash crucible.sh tests/` the same way you would on Linux. This is the recommended path for Windows users who do any amount of shell scripting.
- **Git Bash** — installs alongside Git for Windows and ships bash 4+. Open the Git Bash shell and run `bash crucible.sh tests/`. Note that Git Bash uses `/c/Users/...` style paths internally; this is transparent for most tests.

PowerShell and cmd.exe will not work — crucible needs bash, not a POSIX-flavored Windows shell.

## Verify the install

From your repo root:

```bash
bash crucible.sh --version
```

You should see `crucible 0.1.0` (or whatever version you pulled).

## What's next

- Write your first test in [Your first test](Your-first-test).
- Already have tests? See [Running tests](Running-tests) for the invocation patterns.
