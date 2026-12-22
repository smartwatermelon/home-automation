# Architecture and integration boundaries

Status: documentation snapshot, December 2026. This is a conceptual overview, not an export of the running system.

## Roles

- **Home Assistant** integrates devices and is the intended home for device logic and automations.
- **Apple Home and Siri** provide household controls, scenes, and voice entry points. Selected Home Assistant entities are exposed through HomeKit bridges or standalone accessories.
- **Alexa** remains operational during migration. Its routines must not be removed until replacements are verified.
- **Bond** provides fan and light controls to Home Assistant.
- **Music Assistant** connects music sources and players. Playback, announcements, and timers need individual tests.
- **Ecobee** provides thermostat modes and occupancy and temperature readings.
- **IFTTT and virtual controls** form parts of existing routines; replacing them requires tracing and testing the complete chain.
- **Supporting MCP services** expose selected interfaces to an assistant. Source, permissions, deployments, and credentials are separate concerns.

## Assistant access

| Connector | Service runtime | Tunnel path |
| --- | --- | --- |
| Alexa MCP | A read-only MCP container on the home server | The same deployment runs the tunnel client. A separate local stdio registration remains available on the Mac. |
| Home Assistant MCP | HA-MCP inside the Home Assistant Container | The Home Assistant-managed tunnel forwards to HA-MCP on loopback inside that container. |
| HomeKit MCP | A signed, headless Mac Catalyst app in the authorized macOS user session | The home server tunnel forwards to the Mac’s authenticated HTTPS gateway, which reaches the app through a local stdio gateway. |

The private connectivity runbook records deployment paths, connector registrations and recovery checks.

## HomeKit exposure

The installation has several Home Assistant HomeKit bridges organized partly by entity type, plus standalone media accessories. [Milestone 1](milestone-1.md) narrowed exposure using explicit entity lists across the eight existing HomeKit entries. Keep duplicate players and unneeded telemetry in Home Assistant. Changing bridge identities or filters can affect rooms, scenes, automations, and Shortcuts.

The desired end state is an intentional set of useful controls, with descriptive bridges and appropriate rooms. Avoid unnecessary maintenance switches, duplicate media controls, unused devices, and Alexa accessories unless a confirmed Home dependency requires one.

The detailed home-specific inventory remains outside this public repository. It is a snapshot and needs to be refreshed before changes.

## Recovery

Home Assistant has encrypted backups on more than one destination. Git history does not replace a full backup, its encryption key, container configuration, or a tested restore procedure. See the [backup policy and restore acceptance criteria](data-policy.md#restore-acceptance).
