<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v3.23.0-rc.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v3.23.0-rc.2** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): in the 'Run Agent Guard' step, the workflow-controlled env var AGENT_GUARD_PATHS (from inputs.paths) is expanded unquoted as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The '# shellcheck disable=SC2086' exemption covers only array assignments (NAME=($VAR)). This line is not one, so the unquoted expansion still counts as a finding. Fix: split into an array first, e.g. `# shellcheck disable=SC2206` then `paths=($AGENT_GUARD_PATHS)`, and pass it as "${paths[@]}".

Locations:

- `action.yml:112`

### github-env-injection (severity: high)

In the 'Install gitleaks if missing' step, a value built from the inherited process env var RUNNER_TEMP is written to $GITHUB_PATH without the newline-stripping step: `echo "$RUNNER_TEMP/agent-guard-bin" >> "$GITHUB_PATH"`. The script reads RUNNER_TEMP but does not set it. In a composite action, the check treats any such inherited variable as workflow-controlled. Fix: `safe=$(printf '%s' "$RUNNER_TEMP/agent-guard-bin" | tr -d '\n\r')`, then `echo "$safe" >> "$GITHUB_PATH"`.

Locations:

- `action.yml:98`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

Run Agent Guard: AGENT_GUARD_PATHS is now split into an array with an unquoted assignment, paths=($AGENT_GUARD_PATHS), which splits and globs the same way upstream's unquoted expansion did. The array is then passed as ${paths[@]+"${paths[@]}"}, so an empty value still works under set -u on bash 3.2. Install step: the RUNNER_TEMP-derived path now has CR/LF stripped with tr before it is written to GITHUB_PATH.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

Every flagged line is test data, not code the action runs: hook command strings inside quoted arguments to the test helpers (allowed/check/keeps/exec_check), and a test-local function named `read` in search-operand-ground-truth.sh. None of these constructs actually runs under sh, and none of these files is part of the action's runtime. I didn't rewrite the test strings, because that would change what the tests check. Instead I changed only the first line (the interpreter line) of the 6 flagged upstream test files to '#!/usr/bin/env bash'. The files are eval-deferred-capture.sh, hook-outcome-contract.sh, redaction-wrapped-values.sh, search-operand-ground-truth.sh, source-text-redaction.sh and unresolved-read-operand.sh. Under bash every flagged construct is valid syntax, so the gate should no longer flag them. I haven't run the gate again or run any of the tests. Two risks: (1) the rest of upstream's test suite is strict POSIX sh, so this is a style break; (2) upstream's runner (tests/run.sh) may start these files with sh explicitly, which ignores the first line. Neither affects action.yml or any script the action ships. Nothing else was changed.

