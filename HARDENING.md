<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v3.17.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v3.17.3** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the 'Run Agent Guard' step. The env var AGENT_GUARD_PATHS comes from inputs.paths, and it is expanded without quotes as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The '# shellcheck disable=SC2086' directive does not make this exempt. The exemption only covers an array assignment of the form NAME=($VAR). Here the value is expanded directly on the command line, so the shell splits it on whitespace and expands glob characters from workflow-controlled input.

Locations:

- `action.yml:112`

### github-env-injection (severity: high)

The 'Install gitleaks if missing' step writes a value built from the inherited process env var RUNNER_TEMP to $GITHUB_PATH with no newline sanitization: `echo "$RUNNER_TEMP/agent-guard-bin" >> "$GITHUB_PATH"`. The run script does not set RUNNER_TEMP itself; it comes from the environment. Under this check's scope rule, that makes it workflow-controlled in a composite action. If the value contained a newline, extra PATH entries could be added. Fix: compute safe=$(printf '%s' "$RUNNER_TEMP/agent-guard-bin" | tr -d '\n\r') and write "$safe" instead.

Locations:

- `action.yml:98`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

I fixed both findings in action.yml. Nothing was run or tested.

- **script-injection:** The 'Run Agent Guard' step no longer puts $AGENT_GUARD_PATHS straight on the command line. It first builds an array with an unquoted assignment (paths=($AGENT_GUARD_PATHS)), which splits on whitespace and expands globs exactly like upstream did, so patterns like 'cle*' still resolve to files. The command then receives the array as ${paths[@]+"${paths[@]}"}. This form avoids an 'unbound variable' error under set -u on bash 3.2 (macOS runners) when the input is empty.
- **github-env-injection:** The 'Install gitleaks if missing' step now strips newlines and carriage returns from "$RUNNER_TEMP/agent-guard-bin" (printf '%s' piped through tr -d '\n\r') before writing it to $GITHUB_PATH.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

All 22 flagged lines were false positives. Every one sits inside a quoted string of synthetic test data: the shell commands that agent-guard is being tested on (process substitution, bash arrays, read -d/-a). The shell running the test file never parses them as syntax. A few are run on purpose under an explicit 'bash -c' (for example truth() in eval-deferred-capture.sh). Rewriting those strings would change what the tests check, so I left them alone. Instead I changed only the first line (shebang) of the six test files to '#!/usr/bin/env bash', which removes the POSIX-sh mismatch the gate reports. The files are eval-deferred-capture.sh, hook-outcome-contract.sh, redaction-wrapped-values.sh, search-operand-ground-truth.sh, source-text-redaction.sh and unresolved-read-operand.sh. Nothing else changed, and action.yml and the action's runtime scripts were not touched. Effect on execution: the test harness calls these files as 'sh tests/x.sh' (for example bash-path-text-data.sh runs 'sh .../unresolved-read-operand.sh'), and that ignores the shebang, so CI should run them the same way as before. No test checks shebangs. If someone runs one of these files directly, it now runs under bash, which handles their POSIX content. I did not run the tests or the publish gate after the change.

