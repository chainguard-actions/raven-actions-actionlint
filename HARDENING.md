<!-- markdownlint-disable -->

# Hardening Report: raven-actions--actionlint/v2.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **raven-actions--actionlint/v2.2.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: the 'Install dependencies' step puts a GitHub Actions expression straight into the run: script: `run: npm install --prefix "${{ runner.temp }}/actionlint-action" ...`. The value is substituted into the YAML before the shell runs. Read it from the shell instead: "$RUNNER_TEMP/actionlint-action" in bash, or "$env:RUNNER_TEMP/actionlint-action" in pwsh. Because this step picks bash or pwsh at runtime, the simplest fix is to map it through env: (e.g. NPM_PREFIX: ${{ runner.temp }}/actionlint-action) and reference that variable.

Locations:

- `action.yml:242`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 47da6be..3226f5c 100644
--- a/action.yml
+++ b/action.yml
@@ -1,13 +1,11 @@
 # yaml-language-server: $schema=https://www.schemastore.org/github-action.json
 # https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions
----
 name: actionlint
 description: ✅ Run actionlint for validating your GitHub Actions workflow files.
 author: Dariusz Porowski
 branding:
   icon: check-circle
   color: gray-dark
-
 inputs:
   version:
     description: actionlint semver version
@@ -88,12 +86,28 @@ outputs:
   cache-hit:
     description: Cache hit
     value: ${{ steps.tool-cache.outputs.cache-hit || false }}
-
 runs:
   using: composite
   steps:
     - name: Set tool environment
       uses: actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3 # v9.0.0
       id: environment
       with:
         github-token: ${{ inputs.github-token || inputs.token || env.GITHUB_TOKEN }}
@@ -228,23 +242,22 @@ runs:
         INPUT_REPO_NAME: "actionlint"
         INPUT_TOOL_SEMVER: ${{ inputs.version }}
         INPUT_GITHUB_SERVER_URL: ${{ inputs.github-server-url }}
-
     - name: Set cache
       if: ${{ inputs.cache == 'true' }}
       id: tool-cache
       uses: actions/cache@27d5ce7f107fe9357f9df03efb73ab90386fccae # v5.0.5
       with:
         path: ${{ steps.environment.outputs.tool-dir-path }}
         key: ${{ format('{0}-{1}-{2}-{3}', steps.environment.outputs.tool-name, steps.environment.outputs.tool-version-semver, runner.os, runner.arch) }}
-
     - name: Install dependencies
       if: ${{ steps.tool-cache.outputs.cache-hit != 'true' }}
-      run: npm install --prefix "${{ runner.temp }}/actionlint-action" --no-save --no-package-lock --no-audit --no-fund --ignore-scripts --legacy-peer-deps @actions/tool-cache@4.0.0
-      shell: ${{ (runner.os == 'Windows' && 'pwsh') || 'bash' }}
+      env:
+        RUNNER_TEMP_PATH: ${{ runner.temp }}
+      run: npm install --prefix "$RUNNER_TEMP_PATH/actionlint-action" --no-save --no-package-lock --no-audit --no-fund --ignore-scripts --legacy-peer-deps @actions/tool-cache@4.0.0
+      shell: bash
       working-directory: ${{ inputs.working-directory }}
-
     - name: Download tool
       uses: actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3 # v9.0.0
       if: ${{ steps.tool-cache.outputs.cache-hit != 'true' }}
       with:
         github-token: ${{ inputs.github-token || inputs.token || env.GITHUB_TOKEN }}
@@ -294,9 +307,8 @@ runs:
         INPUT_TOOL_DOWNLOAD_URL: ${{ steps.environment.outputs.tool-download-url }}
         INPUT_MATCHER_DOWNLOAD_URL: ${{ steps.environment.outputs.matcher-download-url }}
         INPUT_MATCHER_PATH: ${{ steps.environment.outputs.matcher-path }}
-
     - name: Install tool dependencies
       uses: actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3 # v9.0.0
       if: ${{ inputs.pyflakes == 'true' || inputs.shellcheck == 'true' }}
       id: tool-dependencies
       with:
@@ -360,9 +372,8 @@ runs:
       env:
         INPUT_PYFLAKES: ${{ inputs.pyflakes }}
         INPUT_SHELLCHECK: ${{ inputs.shellcheck }}
-
     - name: Run tool
       uses: actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3 # v9.0.0
       id: tool-runner
       with:
         github-token: ${{ inputs.github-token || inputs.token || env.GITHUB_TOKEN }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

The 'Install dependencies' step in action.yml no longer puts ${{ runner.temp }} straight into its run: script. The path now goes into the step's env: block as NPM_PREFIX (${{ runner.temp }}/actionlint-action), and the script reads it as "$NPM_PREFIX".

I also set that step's shell to bash. It used to pick pwsh on Windows and bash elsewhere, and no single variable syntax works in both. bash is installed on Windows runners (Git Bash), and the previous harden made the same change. I haven't run the action on any runner, so the Windows path in particular is untested.

This re-applies the security part of the previous patch. That patch also removed blank lines; I didn't redo that because it changes nothing about security. All uses: references in action.yml are already pinned to full commit SHAs.

