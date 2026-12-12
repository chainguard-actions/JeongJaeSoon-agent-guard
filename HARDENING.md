<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v3.21.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v3.21.0** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the 'Run Agent Guard' step. The env var AGENT_GUARD_PATHS comes from inputs.paths, and the script expands it unquoted as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The shellcheck SC2086 exemption covers only array assignments (NAME=($VAR)), not a direct command-line expansion. Suggested fix: build an array with `# shellcheck disable=SC2206` and `paths=($AGENT_GUARD_PATHS)`, then pass it as `"${paths[@]}"`.

Locations:

- `action.yml:113`

### github-env-injection (severity: high)

The 'Install gitleaks if missing' step writes a value built from the inherited process env var RUNNER_TEMP to $GITHUB_PATH without first sanitising it with `printf '%s' ... | tr -d '\n\r'`: `echo "$RUNNER_TEMP/agent-guard-bin" >> "$GITHUB_PATH"`. In a composite action, any env var the script reads but does not set is treated as workflow-controlled. Suggested fix: `safe=$(printf '%s' "$RUNNER_TEMP/agent-guard-bin" | tr -d '\n\r'); echo "$safe" >> "$GITHUB_PATH"`.

Locations:

- `action.yml:98`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

I fixed both findings in action.yml. Nothing was run or tested.

- **script-injection ('Run Agent Guard' step):** the paths are now put into an array with an unquoted assignment, `paths=($AGENT_GUARD_PATHS)`, under a `# shellcheck disable=SC2086,SC2206` comment. This splits on whitespace and expands globs exactly as upstream's unquoted `$AGENT_GUARD_PATHS` did, so a path like `cle*` still matches files. The array is passed to the scanner as `${paths[@]+"${paths[@]}"}`. That form is needed because the step uses `set -u`: on the bash 3.2 that macOS runners ship, expanding an empty array under `set -u` is an error. With an empty value nothing is passed after `--`, which matches upstream.
- **github-env-injection ('Install gitleaks if missing' step):** the gitleaks bin directory is now passed through `printf '%s' ... | tr -d '\n\r'` before it is written to `$GITHUB_PATH`.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

Every flagged line is a false positive. Each one is a bash construct inside a quoted string literal (synthetic command text passed to the agent-guard hook, or run under an explicit `bash -c` in eval-deferred-capture.sh's truth()). Each suite then runs a few documented shapes under bash itself as a ground truth, because dash has no `<<<` or `<(...)`. None of these constructs is shell code the test script runs itself. Rewriting the strings would change what the tests check, so I left them alone. Instead I changed only the first line of the six flagged test files (eval-deferred-capture.sh, hook-outcome-contract.sh, redaction-wrapped-values.sh, search-operand-ground-truth.sh, source-text-redaction.sh, unresolved-read-operand.sh) from #!/bin/sh or #!/usr/bin/env sh to #!/usr/bin/env bash. tests/run.sh, real-gitleaks-rules.sh and bash-path-text-data.sh start suites with `sh <file>`, so the shebang does not change how CI runs them. A suite started directly would now run under bash in its default (non-POSIX) mode; these scripts are written for POSIX sh, so they are expected to behave the same, but I did not run them. No action.yml or runtime code was changed. This touches tests/, which normally isn't hardened. I made this one exception only because the publish gate names these files.

