<!-- markdownlint-disable -->

# Hardening Report: raven-actions--actionlint/v2.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **raven-actions--actionlint/v2.3.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is placed directly inside a run: script. In the 'Install dependencies' step: `run: npm install --prefix "${{ runner.temp }}/actionlint-action" ...`. The runner pastes runner.temp into the script text before the shell runs, so this counts as a finding whatever context the value comes from. To fix it, use the runner's own environment variable instead: `--prefix "$RUNNER_TEMP/actionlint-action"` in bash, or `$env:RUNNER_TEMP` in pwsh, because the step picks its shell based on the OS.

Locations:

- `action.yml:250`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Fixed the script-injection finding in the 'Install dependencies' step. The step used to pick its shell per OS (pwsh on Windows, bash elsewhere), and no single way of writing the variable works in both shells. So I split it into two steps with the same if-condition plus an OS check: the bash step uses "$RUNNER_TEMP/actionlint-action" and the pwsh step (Windows) uses "$env:RUNNER_TEMP/actionlint-action". The npm arguments and the working-directory are unchanged. Not tested: I made the edit without running the action.

