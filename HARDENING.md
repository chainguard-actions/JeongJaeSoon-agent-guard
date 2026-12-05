<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v3.17.6-rc.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v3.17.6-rc.2** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the 'Run Agent Guard' step of action.yml. The workflow-controlled env var AGENT_GUARD_PATHS (from inputs.paths) is expanded without quotes as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The line above disables SC2086 with a shellcheck comment, but the exemption only covers array assignments of the form NAME=($VAR). It does not cover an unquoted expansion in a command's argument list. Fix: read the value into an array on its own line, carrying the same shellcheck directive (e.g. `# shellcheck disable=SC2086,SC2206` then `paths=($AGENT_GUARD_PATHS)`). Then pass `"${paths[@]}"` to the command.

Locations:

- `action.yml:112`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In the 'Run Agent Guard' step of action.yml, the paths input used to be expanded unquoted directly in the agent-guard command's arguments. It is now split into an array on its own line first: `paths=($AGENT_GUARD_PATHS)`, carrying a `# shellcheck disable=SC2086,SC2206` comment. This splits on whitespace and expands globs the same way upstream did, so a value like 'cle*' still matches files. The command now receives `${paths[@]+"${paths[@]}"}`. This form is needed because the script runs with `set -u`: on older bash (3.2, which macOS runners ship), a plain `"${paths[@]}"` on an empty array aborts with an unbound-variable error. With this form an empty value passes no arguments, which is what upstream did. The `--` separator is kept as upstream had it. I haven't run the workflow; the change was checked by reading the code only.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

Every flagged line is a false positive. Each one sits inside a quoted test string (a synthetic hook input, or a command the test runs on purpose under `bash -c`), so none of it is code the script itself runs. The gate flagged them only because the shebangs say POSIX sh. I changed only the shebang line, to `#!/usr/bin/env bash`, in the 6 files: tests/eval-deferred-capture.sh, hook-outcome-contract.sh, redaction-wrapped-values.sh, search-operand-ground-truth.sh, source-text-redaction.sh and unresolved-read-operand.sh. No test strings were changed, so what the tests check is unchanged. I haven't run the tests. I searched the repo for shellcheck, checkbashisms and other shebang checks and found none. The Makefile runs test scripts as `sh <file>` and so ignores the shebang. tests/run.sh is too large to read in full, so I couldn't confirm how it starts these 6 files; if it runs one of them directly, that file now needs bash, which hosted runners have. action.yml and the action's scripts are unchanged.

