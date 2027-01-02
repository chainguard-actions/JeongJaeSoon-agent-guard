<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v4.0.0-rc.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v4.0.0-rc.6** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation: in action.yml, the 'Run Agent Guard' step expands the workflow-controlled env var AGENT_GUARD_PATHS (from inputs.paths) unquoted as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The SC2086 exemption covers only unquoted expansion inside an array assignment (NAME=($VAR)). This is a bare command argument, so the value is split on whitespace and glob characters in it are expanded. Fix it with the hardened array form: `# shellcheck disable=SC2206` then `paths=($AGENT_GUARD_PATHS)`, followed by `... scan-path -- "${paths[@]}"`.

Locations:

- `action.yml:47`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

action.yml 'Run Agent Guard' step: replaced bare unquoted $AGENT_GUARD_PATHS argument with unquoted array assignment paths=($AGENT_GUARD_PATHS) (preserves upstream whitespace split + globbing, e.g. 'cle*'), then passed ${paths[@]+"${paths[@]}"} — quoted expansion that is also safe under set -u with an empty array on bash 3.2 (macOS).

