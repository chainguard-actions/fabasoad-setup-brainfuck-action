<!-- markdownlint-disable -->

# Hardening Report: fabasoad--setup-brainfuck-action/v1.2.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--setup-brainfuck-action/v1.2.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml references an action by a mutable tag instead of a full 40-character commit SHA: `uses: actions/setup-python@v6`.

Locations:

- `action.yml:52`

### script-injection (severity: high)

Rule (b) violation in step 'Install brainfucky': the env var VERSION comes from inputs.version or steps.latest-release.outputs.version, both of which the workflow can control. It is expanded without quotes in `run: python -m pip install brainfucky==${VERSION}`. It should be double-quoted: `python -m pip install "brainfucky==${VERSION}"`.

Locations:

- `action.yml:75`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b901fea..a65e61e 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 name: Setup Brainfuck
 author: Yevhen Fabizhevskyi
 description: "This GitHub action installs one of the brainfuck interpreters called brainfucky"
@@ -30,6 +29,23 @@ outputs:
 runs:
   using: "composite"
   steps:
     - name: Validate inputs
       env:
         INPUT_VERSION: "${{ inputs.version }}"
@@ -37,7 +53,6 @@ runs:
       run: ./validate-inputs.sh "${INPUT_VERSION}" "${INPUT_FORCE}"
       shell: sh
       working-directory: ${{ github.action_path }}/src
-
     - name: Collect info
       id: info
       env:
@@ -45,19 +60,16 @@ runs:
       run: ./collect-info.sh "${INPUT_FORCE}"
       shell: sh
       working-directory: "${{ github.action_path }}/src"
-
     - name: Setup Python
       if: steps.info.outputs.bin-installed == 'false' && steps.info.outputs.python-installed == 'false'
       uses: actions/setup-python@v6
       with:
         token: "${{ inputs.github-token }}"
         python-version: "3.14"
-
     - name: Upgrade pip
       if: steps.info.outputs.bin-installed == 'false'
       run: python -m pip install --upgrade pip
       shell: sh
-
     - name: Get latest release
       if: steps.info.outputs.bin-installed == 'false' && inputs.version == 'latest'
       id: latest-release
@@ -66,15 +78,13 @@ runs:
       run: ./get-latest-release.sh "${TARGET_PIP_PACKAGE}"
       shell: sh
       working-directory: "${{ github.action_path }}/src"
-
     - name: Install brainfucky
       if: steps.info.outputs.bin-installed == 'false'
       id: install-brainfucky
       env:
         VERSION: "${{ case(inputs.version == 'latest', steps.latest-release.outputs.version, inputs.version) }}"
-      run: python -m pip install brainfucky==${VERSION}
+      run: python -m pip install "brainfucky==${VERSION}"
       shell: sh
-
     - name: Print location
       run: |
         . ./logging.sh

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned actions/setup-python to ece7cb06caefa5fff74198d8649806c4678c61a1 (the v6 tag). Quoted the pip install argument as "brainfucky==${VERSION}". That quoting is the security change the previous harden made, now applied again. The rest of the old patch only removed blank lines and the '---' marker, so I didn't redo it. I haven't run the action to test these changes.

