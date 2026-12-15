# Public Project Foundation Implementation Plan

> For agentic workers: use the executing-plans workflow; keep home infrastructure unchanged.

**Goal:** Establish a safe public starting point for documenting and eventually versioning the home automation migration.

**Architecture:** Maintain a public, reviewed record of architecture, decisions, and sanitized examples. Keep full backups and private operating details outside Git. Existing Home Assistant and native application state remain authoritative until a separate import is reviewed.

**Tech stack:** Markdown, Git, and Home Assistant configuration formats when reviewed.

**Spec:** The local repository proposal, amended by the owner's explicit choice of a public GitHub repository. The private source proposal itself is not a public artifact.

## Constraints

- Never import credentials, backup keys, private URLs, raw databases, backups, logs, or Home Assistant internal storage.
- Review configuration, documentation, and code for non-secret private information as well as credential patterns.
- Do not control devices, change integrations, modify deployment configuration, or enable automation while preparing the repository.
- Treat the project as a documented starting point, not a complete backup or deployable live configuration.
- Retain existing template automation and repository settings unless separately requested.

## Tasks

- [x] Inspect the existing repository and its instructions; preserve existing workflows.
- [x] Document the architecture, migration progress and decisions using sanitized descriptions.
- [x] Add a public-repository data policy and ignore rules for common sensitive files.
- [x] Record source inventory and an explicit plan for later reviewed configuration and tool imports.
- [x] Review every proposed file, run a secret scanner and checks for private identifiers, and verify the final diff.
- [x] Open the documentation PR and confirm its branch and initial checks.
- [ ] Verify required checks on the final reviewed head and merge after explicit approval.

## Review focus

- A secret scanner cannot detect every credential or identify all sensitive household details.
- Git ignore rules do not prevent a force-add, a previously tracked secret, or a leak in prose.
- The public repository must not imply that native Home scenes or cloud routines were exported.
- Generated snapshots are not necessarily current; dates and authority must be explicit.
- A Git checkout is not an encrypted backup and does not contain the emergency key.
