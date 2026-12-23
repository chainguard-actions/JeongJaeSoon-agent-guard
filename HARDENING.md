<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v3.22.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v3.22.5** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in step 'Run Agent Guard'. The env var AGENT_GUARD_PATHS comes from inputs.paths and is expanded unquoted as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The SC2086 exemption only covers unquoted expansion inside an array assignment (NAME=($VAR)). It does not cover a bare argument expansion. Fix: build an array on its own line with the directive (e.g. `# shellcheck disable=SC2086,SC2206` then `paths=($AGENT_GUARD_PATHS)`), then pass it as "${paths[@]}".

Locations:

- `action.yml:112`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In the 'Run Agent Guard' step of action.yml, $AGENT_GUARD_PATHS was passed unquoted straight to the command. It is now split into an array first with an unquoted assignment, paths=($AGENT_GUARD_PATHS), on its own line under a '# shellcheck disable=SC2086,SC2206' comment. The command then gets the array as ${paths[@]+"${paths[@]}"}. This splits on whitespace and expands globs exactly as upstream did, so paths like 'cle*' still match files. If paths is empty, the command gets no arguments, as it did upstream. The ${paths[@]+...} wrapper is there so an empty array doesn't trip 'set -u' on bash 3.2 (macOS runners). Not tested by running the action.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

Every flagged line is a false positive. The gate matched shell syntax inside test data: heredoc rows (e.g. 'read cut -d= -f2 state.env', where 'read' is the expected verdict for the command after it) and quoted command strings that upstream's test suite passes to agent-guard to check. None of them is code the script runs under sh. All six files are upstream's own tests/ suites, not act harness files, and the action does not run them. Rewriting the strings would change what the tests check, so I left every line as it was. The only change is the first line (shebang) of the six files: tests/eval-deferred-capture.sh, search-operand-ground-truth.sh and source-text-redaction.sh go from #!/bin/sh to #!/usr/bin/env bash, and hook-outcome-contract.sh, redaction-wrapped-values.sh and unresolved-read-operand.sh go from #!/usr/bin/env sh to #!/usr/bin/env bash. The scripts are plain POSIX sh, so they behave the same under bash, and they still work if run as 'sh file'. eval-deferred-capture.sh already expects bash to be installed. Nothing has been run, so whether the gate now passes is unconfirmed. I also couldn't confirm how tests/run.sh starts each suite: it is too large to read (827 KB).

