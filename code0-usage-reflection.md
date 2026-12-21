# Code0 Usage Reflection

This document is a structured reflection template. Only examples personally performed and independently verified should be retained in the final assessment.

## Example 1 — Understanding an unfamiliar project

- **Goal:** Understand the structure and main components of a project before making changes.
- **How Code0 was used:** Describe the exact Code0 action or prompt used.
- **What helped:** Record the specific files, relationships, or explanation surfaced by the tool.
- **Independent verification:** Confirm the relevant information by opening the source files and tracing the implementation.
- **Evidence:** Add a screenshot or a reproducible example.

## Example 2 — Locating a feature or workflow

- **Goal:** Find where a particular feature is implemented.
- **How Code0 was used:** Record the exact query and the result.
- **What helped:** Explain how the tool narrowed the search.
- **Independent verification:** Check the referenced files and call flow manually.
- **Evidence:** Add a screenshot or file references.

## Example 3 — Repository onboarding

- **Goal:** Add a GitHub-hosted project to a usable Code0 workspace.
- **Observation:** The developer reported difficulty getting a project from a URL into a local workspace.
- **Independent verification:** Record the exact steps, extension version, error message, and whether the issue can be reproduced.
- **Evidence:** Add a screenshot of the actual workflow.

## Example 4 — Authentication and connection recovery

- **Goal:** Establish and maintain a working Code0 connection.
- **Observation:** The developer reported token-expiry and connection interruptions.
- **Independent verification:** Record the exact authentication state, error text, recovery steps, and whether reconnecting resolved the issue.
- **Evidence:** Add a redacted screenshot. Never include tokens, secrets, or private repository data.

## Example 5 — Implementation assistance and validation

- **Goal:** Use Code0 assistance during a development task.
- **How Code0 was used:** Describe the exact prompt and code change, if applicable.
- **What helped:** Explain which part of the task was accelerated.
- **Independent verification:** Run the relevant build, tests, or manual checks and record the actual result.
- **Evidence:** Add command output or a screenshot with sensitive information removed.

## Reflection

The key lesson to investigate is whether repository onboarding, authentication recovery, and connection diagnostics allow developers to reach Code0's core code-understanding experience without unnecessary interruption.

Do not claim a task was completed or verified unless it was personally performed and the result was observed.


## Additional evidence — Codex workspace troubleshooting (separate tool)

The following are authentic prior Codex interactions from the developer's MERN Labour Management System workflow. They are included as supporting context about the developer's experience with AI-assisted engineering tools, **not as Code0 usage examples**.

### Example A — Read-only project analysis attempt

- **Goal:** Ask Codex to inspect the MERN project workspace without changing files.
- **Prompt used:** “Analyze this MERN project workspace… Do not create, modify or delete any files.”
- **Observed result:** The developer reported that the Codex app-server connection closed before the analysis could be completed.
- **Verification status:** The requested project analysis was not completed in that attempt; no successful output is claimed.

### Example B — Workspace access check

- **Goal:** Check whether Codex could access the repository workspace and enumerate visible files.
- **Prompt used:** “Can you connect to this repository? Confirm whether you can access the project workspace. List the files and folders you can currently see. Do not modify any files.”
- **Observed result:** Codex reported that workspace access was blocked. Repository access/indexing problems were also observed during the troubleshooting.
- **Verification status:** The workspace listing was not successfully completed in that attempt; no successful repository analysis is claimed.

### How this evidence is used

These examples show real prompts and reported outcomes from Codex. They must remain clearly labelled as Codex, not Code0. They do not replace the required firsthand Code0 examples. To complete the Code0 portion, add actual Code0 prompts/actions, observed outputs, independent checks, and redacted screenshots after performing those steps in Code0.
