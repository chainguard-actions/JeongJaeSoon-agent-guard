<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v4.0.0-rc.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v4.0.0-rc.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): in the composite step 'Run Agent Guard', the env var AGENT_GUARD_PATHS (from ${{ inputs.paths }}) is expanded unquoted as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The SC2086 exemption covers only array assignments (NAME=($VAR)). This line is a direct command argument, so the exemption does not apply. Fix: split the list into an array on a line with the shellcheck directive (`# shellcheck disable=SC2086,SC2206` then `paths=($AGENT_GUARD_PATHS)`), then pass "${paths[@]}".

Locations:

- `action.yml:47`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In action.yml, the unquoted $AGENT_GUARD_PATHS command argument was replaced with an unquoted array assignment paths=($AGENT_GUARD_PATHS) under '# shellcheck disable=SC2086,SC2206'. This keeps upstream's whitespace split and glob behavior. The array is then expanded as ${paths[@]+"${paths[@]}"} so an empty value is safe under set -u on bash 3.2 (macOS).

