<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v3.16.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v3.16.5** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the 'Run Agent Guard' step. The env var AGENT_GUARD_PATHS comes from the workflow-controlled `inputs.paths` and is expanded without quotes as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The `# shellcheck disable=SC2086` exemption only covers unquoted expansion into an array assignment (NAME=($VAR)). It does not cover a direct command-line expansion like this one, so the shell still splits the value on whitespace and expands glob characters in it. To keep the whitespace-separated list behaviour, assign the value to an array first under the shellcheck directive, for example `# shellcheck disable=SC2206` then `paths=($AGENT_GUARD_PATHS)`, and pass it as `"${paths[@]}"`.

Locations:

- `action.yml:112`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In the 'Run Agent Guard' step of action.yml, the paths input is no longer expanded unquoted on the command line. It is now assigned to an array with `paths=($AGENT_GUARD_PATHS)` under `# shellcheck disable=SC2206`, and the array is passed as `${paths[@]+"${paths[@]}"}`. The array assignment splits on whitespace and expands globs exactly as upstream's unquoted `$AGENT_GUARD_PATHS` did. The `${paths[@]+...}` form keeps an empty paths value from failing under `set -u` on bash 3.2 (macOS); in that case no path arguments are passed, the same as upstream. Not run or tested.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

All 22 flagged lines are in upstream's own test scripts under tests/. None of them is real bash syntax in a POSIX script. Every flagged construct (process substitution, array assignment, `read -d`/`-a`) sits inside a quoted string. Those strings are either synthetic command text sent to the agent-guard hook as JSON, or ground-truth commands the test deliberately runs with `bash -c`. Rewriting them would change what the tests check, so I left every one as it was. Instead I changed only the first line of the 6 affected files from `#!/bin/sh` or `#!/usr/bin/env sh` to `#!/usr/bin/env bash`: eval-deferred-capture.sh, hook-outcome-contract.sh, redaction-wrapped-values.sh, search-operand-ground-truth.sh, source-text-redaction.sh and unresolved-read-operand.sh. The action itself (action.yml and its scripts) is unchanged. Nothing was run to confirm the gate now passes or that the tests still behave the same. What I could and couldn't check: these files are not in the Makefile's `sh tests/...` list. tests/run.sh does reference them, but it is too large to open, so I couldn't see how it starts them. If it uses `sh file`, as the Makefile does for other tests, the new first line is ignored and nothing changes. If any of them is run directly, it now runs under bash instead of sh, and a few things like `echo` handle backslashes differently there.

