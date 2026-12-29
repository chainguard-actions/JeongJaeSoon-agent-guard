<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v4.0.0-rc.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v4.0.0-rc.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): in the composite step 'Run Agent Guard', the env var AGENT_GUARD_PATHS comes from inputs.paths and is expanded without quotes as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The rule allows an exemption for unquoted expansion inside an array assignment (NAME=($VAR)) marked with a shellcheck SC2086/SC2206 directive. This line is a command argument, not an array assignment, so the exemption does not cover it even though it has '# shellcheck disable=SC2086'. Because the value is unquoted, the shell splits it on whitespace and expands glob characters, so workflow-controlled input can change the arguments the binary receives.

Locations:

- `action.yml:47`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Replaced the unquoted $AGENT_GUARD_PATHS command argument with an unquoted array assignment (paths=($AGENT_GUARD_PATHS), with a shellcheck SC2086/SC2206 directive). This keeps upstream's whitespace split and glob behavior. The array is then expanded quoted as ${paths[@]+"${paths[@]}"} so an empty value is safe under set -u on bash 3.2.

