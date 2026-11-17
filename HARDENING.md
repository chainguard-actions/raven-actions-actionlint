<!-- markdownlint-disable -->

# Hardening Report: raven-actions--actionlint/v2.1.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **raven-actions--actionlint/v2.1.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8fc0b4f..e7438c1 100644
--- a/action.yml
+++ b/action.yml
@@ -1,13 +1,11 @@
 # yaml-language-server: $schema=https://json.schemastore.org/github-action.json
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
@@ -84,12 +82,28 @@ outputs:
   cache-hit:
     description: Cache hit
     value: ${{ steps.tool-cache.outputs.cache-hit || false }}
-
 runs:
   using: composite
   steps:
     - name: Set tool environment
       uses: actions/github-script@ed597411d8f924073f98dfc5c65a23a2325f34cd # v8.0.0
       id: environment
       with:
         github-token: ${{ inputs.github-token || inputs.token || env.GITHUB_TOKEN }}
@@ -193,23 +207,20 @@ runs:
         INPUT_REPO_OWNER: "rhysd"
         INPUT_REPO_NAME: "actionlint"
         INPUT_TOOL_SEMVER: ${{ inputs.version }}
-
     - name: Set cache
       if: ${{ inputs.cache == 'true' }}
       id: tool-cache
       uses: actions/cache@cdf6c1fa76f9f475f3d7449005a359c84ca0f306 # v5.0.3
       with:
         path: ${{ steps.environment.outputs.tool-dir-path }}
         key: ${{ format('{0}-{1}-{2}-{3}', steps.environment.outputs.tool-name, steps.environment.outputs.tool-version-semver, runner.os, runner.arch) }}
-
     - name: Install dependencies
       if: ${{ steps.tool-cache.outputs.cache-hit != 'true' }}
       run: npm install --no-save --ignore-scripts --legacy-peer-deps @actions/tool-cache@3.0.1
       shell: ${{ (runner.os == 'Windows' && 'pwsh') || 'bash' }}
       working-directory: ${{ inputs.working-directory }}
-
     - name: Download tool
       uses: actions/github-script@ed597411d8f924073f98dfc5c65a23a2325f34cd # v8.0.0
       if: ${{ steps.tool-cache.outputs.cache-hit != 'true' }}
       with:
         github-token: ${{ inputs.github-token || inputs.token || env.GITHUB_TOKEN }}
@@ -243,9 +254,8 @@ runs:
         INPUT_TOOL_DOWNLOAD_URL: ${{ steps.environment.outputs.tool-download-url }}
         INPUT_MATCHER_DOWNLOAD_URL: ${{ steps.environment.outputs.matcher-download-url }}
         INPUT_MATCHER_PATH: ${{ steps.environment.outputs.matcher-path }}
-
     - name: Install tool dependencies
       uses: actions/github-script@ed597411d8f924073f98dfc5c65a23a2325f34cd # v8.0.0
       if: ${{ inputs.pyflakes == 'true' || inputs.shellcheck == 'true' }}
       id: tool-dependencies
       with:
@@ -309,9 +319,8 @@ runs:
       env:
         INPUT_PYFLAKES: ${{ inputs.pyflakes }}
         INPUT_SHELLCHECK: ${{ inputs.shellcheck }}
-
     - name: Run tool
       uses: actions/github-script@ed597411d8f924073f98dfc5c65a23a2325f34cd # v8.0.0
       id: tool-runner
       with:
         github-token: ${{ inputs.github-token || inputs.token || env.GITHUB_TOKEN }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

No changes made to action.yml; nothing in the current file needs fixing. All uses: are pinned to full commit SHAs (actions/github-script v8.0.0, actions/cache v5.0.3). Every github-script step gets its inputs and step outputs through env: and reads them with process.env, with no ${{ }} inside the scripts. The only run: step is a fixed npm install with no expressions. There are no shell writes to GITHUB_ENV/GITHUB_OUTPUT/GITHUB_PATH, no curl|sh, no hardcoded credentials, and no use of the mirror's action_ref. The visible lines of the previous patch only remove the '---' marker and blank lines, which are formatting changes. Its hunk headers say about 16 lines were added near the start of runs.steps, but those lines are missing from the diff, so they could not be re-applied. Nothing in the current code calls for such an addition.

