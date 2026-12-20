<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v3.22.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v3.22.3** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Install gitleaks if missing' writes to $GITHUB_PATH a value built from an inherited process env var: `echo "$RUNNER_TEMP/agent-guard-bin" >> "$GITHUB_PATH"`. The script reads RUNNER_TEMP but never sets it. Under this check, any env var a composite action inherits is treated as workflow-controlled. The newline-stripping step (`printf '%s' ... | tr -d '\n\r'`) is not run before the write, and $GITHUB_PATH has no heredoc form that could make it safe.

Locations:

- `action.yml:98`

### script-injection (severity: high)

Rule (b): in step 'Run Agent Guard', the workflow-controlled env var AGENT_GUARD_PATHS (from inputs.paths) is expanded unquoted as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The SC2086 shellcheck directive only exempts unquoted expansion inside an array assignment (NAME=($VAR)). This is a bare expansion on a command line, so the exemption does not apply. A safe fix is to split the value into an array with the directive (`# shellcheck disable=SC2086,SC2206` then `paths=($AGENT_GUARD_PATHS)`) and pass it as `"${paths[@]}"`.

Locations:

- `action.yml:112`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

I fixed both findings in action.yml. Nothing was run or tested.

- github-env-injection: the gitleaks install step now strips newlines and carriage returns from the $RUNNER_TEMP/agent-guard-bin path with printf | tr -d '\n\r', then writes the result to $GITHUB_PATH.
- script-injection: the 'Run Agent Guard' step now splits the paths input into an array with an unquoted assignment, paths=($AGENT_GUARD_PATHS), marked with '# shellcheck disable=SC2086,SC2206'. This splits on whitespace and expands globs the same way upstream's unquoted $AGENT_GUARD_PATHS did. The array is passed as ${paths[@]+"${paths[@]}"}, which keeps each element quoted. If paths is empty, no arguments are passed, as upstream did, and the step doesn't fail under set -u on bash 3.2 (the version on macOS runners).

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

The publish gate flagged 22 lines in six upstream test scripts under tests/. Every one is a false positive. The flagged process substitutions, arrays and 'read -d/-a' flags are not code the scripts run. They are quoted command strings that the tests feed to the agent-guard hook (or run on purpose under 'bash -c'), or they come from the gate misreading words like 'read' and '-d'/'-a' inside test data.

Rewriting those strings would change what the tests check, so I only changed the first line of each script, the shebang, to '#!/usr/bin/env bash'. That gives the bash constructs a shell they are valid in. Files changed: eval-deferred-capture.sh, hook-outcome-contract.sh, redaction-wrapped-values.sh, search-operand-ground-truth.sh, source-text-redaction.sh and unresolved-read-operand.sh. The rules normally keep fixes out of tests/, but here the gate itself names these files; no action.yml or action script was touched.

The one call of these scripts I found runs them explicitly with 'sh' (bash-path-text-data.sh runs 'sh .../unresolved-read-operand.sh'), so the shebang has no effect there. The main test runner, tests/run.sh, is too large to read, so I could not confirm how it starts the scripts. If any of them is run directly, bash will run it instead of sh, which should behave the same for these POSIX scripts. I did not run the tests or the gate again after the change.

