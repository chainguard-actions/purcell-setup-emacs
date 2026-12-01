<!-- markdownlint-disable -->

# Hardening Report: purcell--setup-emacs/v8.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **purcell--setup-emacs/v8.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is put straight into the run: command in a composite step. The line is `run: ${{ github.action_path }}/install.sh`. The expression is substituted into the script text before bash parses it. Fix: use the runner-provided env var with quotes instead, i.e. `run: "$GITHUB_ACTION_PATH/install.sh"`.

Locations:

- `action.yml:10`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. install-nix.sh writes the inherited process environment variable `INPUT_NIX_PATH` to `$GITHUB_ENV` without sanitization: `echo "NIX_PATH=${INPUT_NIX_PATH}" >> "$GITHUB_ENV"`. This is a composite action that inherits env from the calling workflow, so `INPUT_NIX_PATH` is workflow-controlled and must be treated as untrusted. A newline embedded in the value could inject arbitrary variables into the GitHub environment. The fix requires sanitizing the value first: `safe=$(printf '%s' "${INPUT_NIX_PATH}" | tr -d '\n\r')` then `echo "NIX_PATH=${safe}" >> "$GITHUB_ENV"`.

Locations:

- `install-nix.sh:96`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. install-nix.sh writes the inherited process environment variable `RUNNER_TEMP` to `$GITHUB_ENV` without sanitization: `echo "TMPDIR=${RUNNER_TEMP}" >> "$GITHUB_ENV"`. `RUNNER_TEMP` is set by the calling workflow environment and is therefore workflow-controlled/untrusted for the purposes of this check. A newline embedded in the value could inject arbitrary variables into the GitHub environment. The fix requires sanitizing the value first: `safe=$(printf '%s' "${RUNNER_TEMP}" | tr -d '\n\r')` then `echo "TMPDIR=${safe}" >> "$GITHUB_ENV"`.

Locations:

- `install-nix.sh:101`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f8c8a4a..2d61f15 100644
--- a/action.yml
+++ b/action.yml
@@ -7,7 +7,24 @@ inputs:
 runs:
   using: 'composite'
   steps:
-    - run: ${{ github.action_path }}/install.sh
+    - run: "$GITHUB_ACTION_PATH/install.sh"
       shell: bash
       env:
         INPUT_VERSION: ${{ inputs.version }}

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed install-nix.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/install-nix.sh b/install-nix.sh
index a57a015..06a3ff7 100755
--- a/install-nix.sh
+++ b/install-nix.sh
@@ -111,12 +111,14 @@ echo "/nix/var/nix/profiles/default/bin" >> "$GITHUB_PATH"
 echo "$HOME/.nix-profile/bin" >> "$GITHUB_PATH"
 
 if [[ -n "${INPUT_NIX_PATH:-}" ]]; then
-  echo "NIX_PATH=${INPUT_NIX_PATH}" >> "$GITHUB_ENV"
+  safe_nix_path=$(printf '%s' "${INPUT_NIX_PATH}" | tr -d '\n\r')
+  echo "NIX_PATH=${safe_nix_path}" >> "$GITHUB_ENV"
 fi
 
 # Set temporary directory (if not already set) to fix https://github.com/cachix/install-nix-action/issues/197
 if [[ -z "${TMPDIR:-}" ]]; then
-  echo "TMPDIR=${RUNNER_TEMP}" >> "$GITHUB_ENV"
+  safe_runner_temp=$(printf '%s' "${RUNNER_TEMP}" | tr -d '\n\r')
+  echo "TMPDIR=${safe_runner_temp}" >> "$GITHUB_ENV"
 fi
 
 # Close the log message group which was opened above

```

Locations:

- `install-nix.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

action.yml: replaced `run: ${{ github.action_path }}/install.sh` with `run: "$GITHUB_ACTION_PATH/install.sh"` (shell: bash). install-nix.sh: newlines/CRs are stripped from INPUT_NIX_PATH and RUNNER_TEMP before they are written to $GITHUB_ENV. Both prior fixes are re-applied. Errexit/pipefail behavior is unchanged (script runs with set -euo pipefail).

