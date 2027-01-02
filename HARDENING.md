<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v4.0.0-rc.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v4.0.0-rc.5** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation: the workflow-controlled env var AGENT_GUARD_PATHS (set from ${{ inputs.paths }}) is expanded without quotes as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The `# shellcheck disable=SC2086` exemption only covers an unquoted expansion inside an array assignment (NAME=($VAR)). This is a direct command-argument expansion, so the exemption does not apply. Fix: split the value into an array first, e.g. `# shellcheck disable=SC2206` followed by `paths=($AGENT_GUARD_PATHS)`, then pass "${paths[@]}".

Locations:

- `action.yml:47`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

action.yml: inputs.paths is now split into a bash array with an unquoted array assignment, paths=($AGENT_GUARD_PATHS), marked '# shellcheck disable=SC2206'. The array is then passed as ${paths[@]+"${paths[@]}"}. This splits on whitespace and expands globs exactly as upstream's unquoted $AGENT_GUARD_PATHS did. The ${paths[@]+...} form keeps an empty input passing no arguments, and stops 'set -u' from failing on an empty array under bash 3.2 (macOS). No tests were run.

