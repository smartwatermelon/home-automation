# Home automation foundation audit

December 15, 2026 · Local working copy. Review the operational details before publication.

## Decision summary

The ROMANO Alexa connector provided a read from this exact Codex session on MIMOLETTE. Home Assistant and Apple Home both provided reads and successful writes, with physical confirmation and successful restoration. The office fixture exposes power only. The HA tunnel runs inside the Home Assistant container. The Shelly transmit path is supported by the deployed integration code and configuration. Per-command radio attribution was unavailable. The public foundation PR remains open and unmerged.

## Documentation PR review

[PR #1](https://github.com/smartwatermelon/home-automation/pull/1), `docs/public-foundation` at `0b8fe86ba75ffb241b1f2f33821b7b4b0de516c1` into `main` at `3a33c1d53050c36c2d0c026a6af1f26dcad41e10`. Reviewed the full eight-file diff and the base README. Both Git and GitHub CLI resolved through installed shell wrappers. The repository is public. Standards check passed and Dependabot auto-merge was skipped. No review was posted.

- **Medium · `docs/architecture.md:13`** — The MCP description omits the split between runtime and ingress. A reader could reasonably assume the ROMANO connector replaces the Mac. Add a sanitized dependency diagram and point maintainers to the private recovery runbook. Include the alternate local Alexa client path and the distinction between the old and current HA connectors.
- **Medium · `docs/architecture.md:26` and `docs/migration-status.md:11`** — Backup protection and destinations are documented, and the latest automatic backup returned protected copies on three agents with no failures. The docs need an explicit recovery acceptance task covering key retrieval, an isolated restore, and a representative Home Assistant validation. Archive listing and prior checksum comparison cover separate parts of recovery.
- **Low · `docs/migration-status.md:12`** — Specify which HA-MCP installation was updated and how the tunnel connector relates to it. The current connector reports 9.5.0, while the older standalone tunnel stack is absent from Docker's running and stopped container inventory.
- **Low · `docs/superpowers/plans/2026-12-10-public-project-foundation.md:28`** — The publication/checklist item is unchecked on the already published PR branch. Define whether it refers to PR publication or merge to main so the checklist has a verifiable completion state.

Live corroboration: HA Core 2026.12.2 runs in a ROMANO container and the configuration check returned valid. HA reports eight HomeKit entries and a loaded Bond integration. Music Assistant is running as a ROMANO container. Alexa routine inventory is reachable. The latest automatic backup listing reports a protected local copy and two protected Synology copies. The historical upgrade classification, prior archive checksum comparisons, full scene/Shortcut coverage, and other historical device tests were not independently repeated here.

## Local clones and runtime

The audit enumerated the top-level Developer directories and Git roots, then checked relevant README and deployment references, applicable LaunchAgents, the local Codex MCP list, and the ROMANO container inventory. The four primary Developer paths share filesystem device and inode with their Workspaces counterparts.

| Clone | Evidence and disposition |
| --- | --- |
| `alexa-mcp` | Local checkout at `a369d5f`. Local Codex still has an enabled stdio entry pointing to this checkout's built output. ROMANO separately runs its own Alexa MCP image, with its own persistent auth mount, and served the audit read. The local registration is still configured. Its usage by other sessions and deployed source revision remain unverified. |
| `ha-mcp` | Checkout at `7b50b561`. No local HA entry appeared in the Codex MCP list. ROMANO HA includes `ha_mcp_tools` 9.5.0 and `hass_codex_tunnel_mcp` 0.1.0. The old standalone deployment directory remains, with no corresponding Docker container. The checkout is a source/development candidate. Its role in building the active package has not been established. |
| `HomeKitMCP` | Checkout at `0c15709`. Source and maintenance candidate for the separately installed Mac Catalyst app. Both MIMOLETTE gateway jobs are running. ROMANO runs the HomeKit tunnel client. Installed binary-to-checkout revision remains unverified. |
| `scripts` | Tracked HomeKit stdio and HTTPS LaunchAgent templates and sync tooling. Both named installed jobs are running on MIMOLETTE. The clone is an operational source for launch configuration. Exact installed parity remains unverified. |
| `home-automation` | Project documentation and audit on the main worktree. No deployment role observed. |
| `mac-server-setup` | Contains Home Assistant proxy-related test material. No live checkout dependency was established. |
| `vpn-lan-bridge`, `dotfiles`, `private-docs` | No direct home-automation MCP runtime dependency established in the targeted inspection. Broader network and workstation dependencies remain unverified. |

## Connector access from this Codex session

| Path | Read | Write capability and observed result |
| --- | --- | --- |
| Alexa MCP ROMANO | Returned one routine with status and trigger data. | All 15 exposed connector tools are read operations. The ROMANO Alexa container confirmed the write-disabled setting. No write attempted. |
| HA-MCP ROMANO (test) | Resolved the ceiling light and read its registry data and attributes. Also read integration, health and backup metadata. | Direct light service calls succeeded. Both HA and Apple Home read the off state and the restored on state. General administrator permissions were not inferred from this control test. |
| HomeKitMCP ROMANO | Found one matching Office Ceiling Light and read its power state. | Targeted off/on calls succeeded. Both Apple Home and HA read the off state and the restored on state. Other accessory and administrative operations were outside the test. |

### Office ceiling light test

The HA target was `light.office_ceiling_fan_main_light` and the Apple Home accessory was Office Ceiling Light. Initial power was on in both systems. HA identified the source platform as `ble_adv` and advertised only `onoff`. Apple Home returned only the power characteristic. The loaded HA Light bridge includes the light domain. The two-way behavior below establishes that the Apple Home control and HA entity resolve to the same fixture.

| Initiating path | Write response | Readback from both systems | Restoration | Physical observation |
| --- | --- | --- | --- | --- |
| Home Assistant | Off and on accepted | Off, then on | On confirmed in both | Owner saw the light go off and back on |
| Apple Home | Off and on accepted | Off, then on | On confirmed in both | Owner saw the light go off and back on |

Brightness and color temperature were unavailable on this target, so there were no starting values to capture or restore. No substitute was controlled. A loaded Shelly config entry uses active BLE scanning. The deployed BLE ADV 2.2.12 code creates a Shelly adapter and sends advertisements over the native Shelly RPC connection. The HA container exposes no local Bluetooth controller in sysfs. The evidence supports Shelly as the transmit path. The test did not capture per-command radio logs.

## ROMANO migration assessment

- **Alexa.** The remote runtime and tunnel are already in place. A separate local stdio registration remains enabled. Compare actual client usage and repeat the single-routine read from every required client before considering retirement. Preserve the read-only setting and independently recoverable authentication. No second Alexa runtime migration is needed for this session.
- **Home Assistant.** Core and the observed MCP components already reside on ROMANO. Live inspection found a running tunnel-client subprocess inside the Home Assistant container. The active tunnel integration targets the same loopback host and port as the installed HA-MCP server. The integration config records the installed package as ha-mcp 9.5.0. Document recovery and re-registration before removing the old deployment directory.
- **Apple Home.** ROMANO already supplies tunnel ingress. MIMOLETTE runs the HTTPS bridge and stdio gateway for the installed app. The source requires Mac Catalyst and Apple's native HomeKit framework, a signed app with HomeKit entitlement, and an account with access to the Home. Retain the Mac runtime and document recovery after logout or reboot. Any later move should be to another eligible Mac, with an Apple Home read and an approved reversible write before cutting over.
- **Music Assistant and device integrations.** Music Assistant and HA already run on ROMANO. The Shelly proxy is a device-side radio path. Moving orchestration cannot replace an active Bluetooth transmitter. Keep hardware dependency and tunnel ingress distinct. Use current HA integration access for automation work and only consider a separate service connector if a concrete capability is missing.
- **Other local tooling.** Preserve the scripts checkout as a potential deployment source for Mac-specific jobs. No dedicated additional home-automation MCP was demonstrated as both locally active and ready to relocate.

## Prioritized remaining work

| Priority | Work | Dependency / acceptance |
| --- | --- | --- |
| P0 · Foundation | Document HA tunnel recovery and re-registration. | Use the verified in-container subprocess and loopback upstream. Record the client registration and repeat the representative connector read after an approved recovery exercise. |
| P0 · Foundation | Resolve PR documentation findings and review public/private boundaries. | Owner reviews changes and approves publication. Required checks pass at the reviewed head. Confirm audit contents are reviewed before staging in the public repository. |
| P1 · Recovery | Run isolated HA restore and retain historical recovery keys. | Requires isolated restore target and authorized access to keys. Restore a selected backup, validate config and representative entity access, and keep production untouched. |
| P1 · Connector cleanup | Verify remote Alexa from every client that needs it and decide whether the local entry remains a fallback. | Exact client read succeeds and write tools remain absent. Any removal requires separate cutover authorization. |
| P1 · Deployment reproducibility | Record running revisions and provenance of Alexa, HA-MCP and HomeKitMCP, including Mac gateway launch definitions and re-registration. | Match running image/package/app versions to source or build inputs and verify steps without replacing live services. |
| P1 · Optional control coverage | If dimming and tunable white matter to the next feature, choose another office fixture with those capabilities and authorize testing it. | Confirm both connectors expose the required operations, then test each path with physical observation and restoration. |
| P2 · Household migration | Reconcile bridge exports and routine dependencies before changing accessories or retiring Alexa routines. | Inventory scenes, automations, Shortcuts and actual voice entry points. Keep existing paths available through replacement verification. Test media and timer behavior separately and confirm voice feedback on the invoking device. |
| P2 · Configuration import | Import reviewed, sanitized configuration examples and maintain a private deployment record. | Inspect full files and history under the PR data policy. Review staged changes and keep keys, internal state and backup archives out of Git. |
