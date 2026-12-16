# Foundation follow-up

December 15, 2026 · Local outcome record. Review before staging in the public repository.

## Documentation and recovery

- Prepared four documentation edits on the local PR branch. The architecture distinguishes service runtime from tunnel ingress, the migration log identifies the active HA deployment, the data policy defines restore acceptance, and the checklist distinguishes opening the PR from approving and merging its final head.
- Updated the existing private connectivity runbook with registration, dependencies, recovery order and acceptance checks for Alexa, Home Assistant and HomeKit. The private runbook is outside this repository.
- Checked the live Compose configurations for all three deployments. HA has a running in-container tunnel client and the configured upstream matches the HA-MCP loopback listener. Alexa confirmed read-only mode and readable persistent authentication. Both HomeKit gateway jobs were running, and the installed app has the HomeKit entitlement.
- Repeated representative reads in this Codex session. Alexa returned one routine, HA returned the office light state, and HomeKit returned four office lights. The reversible write evidence remains in the foundation audit. No new device commands or recovery restarts ran during this stage.

## MIMOLETTE cleanup disposition

| Candidate | Evidence | Decision |
| --- | --- | --- |
| Local Alexa registration | Enabled in Codex and still points at the built server in the local checkout. The ROMANO connector passed in this session. Coverage of other clients and use of the local fallback are unresolved. | Retained. Inventory required client profiles and confirm that each can use ROMANO before optionally disabling the registration. Preserve the current entry and local auth privately for immediate rollback. |
| Local Alexa checkout | Main worktree clean. Two linked worktrees have local branches without upstream tracking, but both exact tips are published on the fork. The active local registration references this checkout. | Retained along with the linked worktrees. Verify the worktrees' maintenance use separately before relocation. |
| Local HA-MCP checkout | Clean, one worktree, no stash or local branch commits outside the checked remote refs. ROMANO uses a pinned installed package, and no local connector or LaunchAgent reference was found. | Retained. Its maintenance use remains unresolved. If the owner confirms it is disposable, move the checkout to a reversible quarantine before testing connector reads again. |
| HomeKit app and gateways | Both Mac jobs and the live ROMANO route are operational. | Retained as production dependencies. |

No clone, registration, or installation was removed.

## Restore exercise and sequencing

The latest three backups were protected across the local and both Synology agents, with no reported destination failures. The private runbook selects a recent NAS copy, identifies the emergency kit and owner sign-in requirements, and proposes a disposable ARM64 Linux VM on MIMOLETTE. Approval and isolation validation precede import. Acceptance covers decryption, configuration validation, owner sign-in, and representative restored state and history. No VM or restore was started.

Before publishing the PR edits, review the public diff and authorize the push. Before bridge or routine cutover, complete the isolated restore exercise and verify that affected Home scenes, automations and Shortcuts have been inventoried. Verify replacement routines end to end before retiring their Alexa paths. This stage made no bridge, routine, or emergency outlet changes.

## Owner-approved cleanup

After the owner confirmed the ROMANO Alexa read was sufficient and the local HA-MCP checkout was unnecessary, removed the global Codex `alexa` registration on MIMOLETTE. Retained the Alexa checkout, linked worktrees and authentication state. To restore the local fallback, follow the MIMOLETTE fallback registration steps in the private connectivity runbook.

Moved the clean HA-MCP checkout at commit `7b50b561` on the same volume into `.home-automation-retired/ha-mcp` under the Workspaces root. Move that directory back to its original Workspaces path to restore it through both Workspaces and Developer. No checkout files were deleted. Verified after both changes that the ROMANO Alexa connector returned a routine and the ROMANO HA connector read the office light.

## Publication and restore drill

The owner authorized pushing the documentation changes and using a disposable VM on MIMOLETTE. PR #1 remains open at commit `7cb4aed`. The standards check passed on that commit. The local audit and follow-up records stayed outside the commit.

The disposable ARM64 VM is running version-matched Home Assistant 2026.12.2 in an unprivileged container with a loopback-only network namespace and no routes. A local-only relay exposes the restore UI on MIMOLETTE. Copied the December 15 ROMANO NAS archive after confirming container isolation, and matched the received archive to the source SHA-256. The owner handled the private browser steps.

The December 15 archive was applied successfully in the isolated lab. After reload, the browser opened an authenticated Home Assistant page and the lab returned HTTP 200. The restored registry contained 1,405 entities including the office ceiling light. The configuration contained 26 automations, the restored SQLite database passed its integrity check, and it contained 76 office-light records from before the backup. The container still had only a loopback interface. The initial configuration check encountered a dependency absent from the offline cache. Downloaded the missing chardet wheel outside the lab and passed it through the read-only transfer mount. The official Home Assistant configuration check then exited zero with offline resolution. Live device, cloud, and tunnel integrations were outside the exercise. The lab was left isolated for inspection.
