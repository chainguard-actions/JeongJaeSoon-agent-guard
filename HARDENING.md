<!-- markdownlint-disable -->

# Hardening Report: JeongJaeSoon--agent-guard/v4.0.0-rc.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **JeongJaeSoon--agent-guard/v4.0.0-rc.4** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation: an env var holding workflow-controlled data (inputs.paths) is expanded without quotes as a command argument: `"${GITHUB_ACTION_PATH}/plugins/agent-guard/bin/agent-guard" scan-path -- $AGENT_GUARD_PATHS`. The exemption for unquoted expansion only covers an array assignment of the form NAME=($VAR) that carries a shellcheck SC2086/SC2206 directive. This is a bare command argument, so the '# shellcheck disable=SC2086' comment does not exempt it. Fix: put the value into an array first, with the directive on the line above (e.g. `# shellcheck disable=SC2086,SC2206` then `paths=($AGENT_GUARD_PATHS)`), and pass it as "${paths[@]}".

Locations:

- `action.yml:48`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

action.yml: the step used to pass $AGENT_GUARD_PATHS unquoted as a bare command argument. It now builds an array with an unquoted assignment, paths=($AGENT_GUARD_PATHS), with a shellcheck SC2086,SC2206 directive on the line above, and passes that array to the command. Paths are still split on whitespace and globs still expand, exactly as upstream did. The array is expanded as ${paths[@]+"${paths[@]}"}, so an empty input does not crash the step under set -u on bash 3.2 (macOS). Not run or tested here.

