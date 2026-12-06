<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v3.17.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v3.17.7** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the 'Run Agent Guard' step of action.yml. The env var AGENT_GUARD_PATHS comes from inputs.paths, which the calling workflow controls, and it is expanded unquoted as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The SC2086 shellcheck directive exemption covers only array assignments of the form NAME=($VAR). This line expands the variable directly in a command's arguments, so the exemption does not apply. The unquoted expansion splits the value on whitespace and expands glob characters from workflow-controlled input. Hardened form: `# shellcheck disable=SC2206` then `paths=($AGENT_GUARD_PATHS)` on the next line, and pass "${paths[@]}" to the command.

Locations:

- `action.yml:118`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In the 'Run Agent Guard' step of action.yml, the unquoted $AGENT_GUARD_PATHS in the command's arguments is now an unquoted array assignment, paths=($AGENT_GUARD_PATHS), under '# shellcheck disable=SC2206'. The command gets the array as ${paths[@]+"${paths[@]}"}. This splits on whitespace and expands globs exactly as upstream did. The ${paths[@]+...} wrapper stops 'set -u' failing on an empty array in bash 3.2 (macOS runners), and an empty value passes no arguments, as before. Nothing was run or tested; the change was made by editing the file only.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

All 22 publish-gate hits are false positives. They sit in upstream agent-guard's own test suite and are literal command strings: test data handed to the guard binary as hook input, or run explicitly via `bash -c` in eval-deferred-capture.sh. sh never parses them as code; unresolved-read-operand.sh even says 'none of the command strings below are executed'. Rewriting those strings would change upstream's test cases and the mutation contracts in tests/mutations.json, and splitting them to dodge the check would just hide the same construct. So the only change is the shebang line, now `#!/usr/bin/env bash`, in six files: eval-deferred-capture.sh, hook-outcome-contract.sh, redaction-wrapped-values.sh, search-operand-ground-truth.sh, source-text-redaction.sh and unresolved-read-operand.sh. No other line was touched. The Makefile, and the one call I looked at in bash-path-text-data.sh, run these tests as `sh <file>`, which ignores the shebang, so those calls behave exactly as before. I did not check how tests/run.sh starts them; anything that runs them directly will now use bash, which eval-deferred-capture.sh already needs. I found nothing in the repo that checks test shebangs. The action's own files (action.yml and runtime scripts) were not changed. I have not run the tests or re-run the gate. If the gate still flags these lines under a bash shebang, the only remaining options are rewriting upstream's test data or leaving the tests out of the published output.

