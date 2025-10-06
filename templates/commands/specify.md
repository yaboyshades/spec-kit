---
name: specify
description: "Start a new feature by creating a specification and feature branch. This is the first step in the Spec-Driven Development lifecycle."
---

<details>
<summary><strong>Accelerated Application (Quickstart)</strong></summary>

**Minimal steps to run the Spec‑Kit specify command in a real repo:**

1. Open a terminal at the repo root and ensure your environment is ready:

   ```sh
   # (Optional) Create and activate a virtual environment
   python -m venv .venv
   source .venv/bin/activate  # or .\.venv\Scripts\Activate.ps1 on Windows
   pip install -r requirements.txt
   ```

2. Run the specify command with your feature description:

   ```sh
   scripts/create-new-feature.sh --json '{"feature": "Add user login with OAuth"}'
   ```

   - This will create and check out a new feature branch, and initialize a spec file using the template.
   - The script prints a JSON object with `BRANCH_NAME` and `SPEC_FILE` (absolute paths).

3. Edit the generated spec file (see path in output) to fill in required sections using `templates/spec-template.md` as a guide.

4. When done, continue with the next phase of the Spec-Driven Development lifecycle.

**Tip:** All file paths are absolute. The script handles branch creation and spec file setup for you.

</details>

Start a new feature by creating a specification and feature branch.

This is the first step in the Spec-Driven Development lifecycle.

Given the feature description provided as an argument, do this:

1. Run the script `scripts/create-new-feature.sh --json "{ARGS}"` from repo root and parse its JSON output for BRANCH_NAME and SPEC_FILE. All file paths must be absolute.
2. Load `templates/spec-template.md` to understand required sections.
3. Write the specification to SPEC_FILE using the template structure, replacing placeholders with concrete details derived from the feature description (arguments) while preserving section order and headings.
4. Report completion with branch name, spec file path, and readiness for the next phase.

Note: The script creates and checks out the new branch and initializes the spec file before writing.
