<!-- markdownlint-disable -->

# Hardening Report: fabasoad--setup-brainfuck-action/v1.1.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--setup-brainfuck-action/v1.1.3** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the expression ${{ inputs.version }} is placed straight into a run: shell command: `run: pip3 install brainfucky==${{ inputs.version }}`. A crafted version value (for example `1.0; malicious-cmd`) would run as shell commands. Fix: pass the input through an env var (VERSION: ${{ inputs.version }}) and use it double-quoted: pip3 install "brainfucky==$VERSION".

Locations:

- `action.yml:17`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Install Brainfuck"; move to env: map

Locations:

- `action.yml:18`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index dc0eb03..d3ee615 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 name: Setup Brainfuck
 author: Yevhen Fabizhevskyi
 description: "This GitHub action installs one of the brainfuck interpreters called brainfucky"
@@ -13,6 +12,25 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Install Brainfuck
-      run: pip3 install brainfucky==${{ inputs.version }}
+      env:
+        VERSION: ${{ inputs.version }}
+      run: pip3 install "brainfucky==$VERSION"
       shell: sh

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved inputs.version into the step's env block as VERSION and changed the command to pip3 install "brainfucky==$VERSION" (shell: sh, POSIX-compatible). This is the same change the previous harden made.

