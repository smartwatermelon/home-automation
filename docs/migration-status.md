# Migration status and history

This is a sanitized project log. Dates record observations and actions, not a guarantee that the system still has the same state.

## Milestone 2.0 — Core feasibility passed · December 22, 2026

Local Push delivered a test notification. Two locked-screen runs returned acknowledgements with no visible activity. A separate test echoed a unique notification body. See the [probe record](milestone-2.md) and [Milestone 2.1 plan](milestone-2-1.md). Audio and long-idle reliability remain unverified. Music Assistant still serves existing routines during migration.

## Milestone 1 — DONE · December 22, 2026

The Apple Home inventory fell from 194 to 135 entries. The final scheduled lighting check passed on December 22. See the [acceptance record](milestone-1.md) for evidence, limits and rollback guidance. Permanent Alexa retirement remains open.

## December 2026

- Inventoried Home Assistant integrations, HomeKit bridges, Apple Home accessories, Alexa routines, and IFTTT and media dependencies.
- Documented desired behavior for lighting, fans, climate, media, feeding, seasonal reminders, and occupancy-related routines. Several capabilities need physical testing or decisions.
- Reloaded Bond after device changes. The owner confirmed that all three newly linked fans respond to speed controls in Apple Home. One fan light responds to Home on/off while the Bond app's control is reported not to work; the cause remains unknown.
- Updated Home Assistant Core to a security-fixed release and verified the running version, configuration check, and integration startup.
- Repaired two Synology backup destinations and enabled scheduled backups. A test backup completed to all selected destinations; copies read back from both NAS devices matched the local archive. A restore test has not been performed.
- Verified HA-MCP 9.5.0 in Home Assistant Container. The live connector uses the Home Assistant-managed tunnel and its loopback endpoint. The older standalone tunnel deployment has no running container.
- Checked a local Bluetooth adapter error: the fan integration uses a connected remote adapter. This did not include a physical control test; the separate pet fountain notification issue remains unresolved.
- Prepared a detailed local Home inventory. Some bridge matches and renamed accessories are inferred; Apple Home scene and Shortcut dependencies are not fully exported.

## Migration checkpoint

- Native Apple Home scenes and Home Assistant replaced tested lighting, cleaning, feeding, vehicle climate, bedtime, and work routines. Routine acceptance used saved scene actions, HA traces, and device or household confirmation where available.
- Representative Apple Home lighting schedules and a Home Assistant speaker volume schedule ran with the HA Alexa Devices integration disabled. A reversible device-off trial began. Full Alexa retirement remains pending.
- Manual Home and Away controls replaced the retained thermostat and notification settings. Legacy occupancy simulation and automatic Away Goodnight were intentionally retired. Vendor applet dependencies still require reconciliation.
- Bedtime and work music were verified through Music Assistant. One-time HomePod alarms were accepted. A seasonal media routine was deferred by owner choice and is outside the trial gate.
- The network check preserves its written result. HA speaker announcements were retired after testing. Apple Intercom remains a separate path for retained reminders.
- A TV pairing repair restored control. An observed power cycle passed, with delayed state reporting. A separate accent fixture was unplugged after a recurrence and removed from active routines. Its companion plug remains independently controllable.
- Verified a [Cherri and MCP authoring workflow](shortcuts-authoring.md) through a real ChatGPT connector compile, native file signing, and a separate native import test.

## Next work

1. Maintain backup recovery keys and retain old keys needed for existing archives.
2. Review Home scenes, automations, groups, and Shortcuts before changing bridge membership or accessory identities.
3. Verify any remaining ambiguous room or accessory matches against the post-cleanup inventory.
4. Physically verify Bond light behavior and dimming before replacing existing smart bulbs.
5. Complete the reversible Alexa-off trial, verify remaining device and account dependencies, and obtain approval before permanently retiring fallback paths.
6. Review and import configuration and supporting tool code using the [import plan](import-plan.md).
7. **Deferred / low priority:** Investigate a Siri-accessible household command to play a sound on an individually selected Find My item (e.g., a pet collar AirTag), without requiring the owner's phone or personal Siri session. Evaluate native Siri support again, then a local HA-to-macOS Find My Accessibility bridge if needed (see historical AirTag support in [Beckon](https://github.com/danielyaa5/beckon)); the iPad Shortcuts bridge is another candidate only if a reliable action becomes available. Test Bluetooth coverage, locked-session operation, guest voice access, request confirmation/failure handling, and rate limiting; do not weaken device security or change anti-tracking protections. Find My item sharing is the interim manual alternative. No implementation or acceptance is claimed.

A requested routine is not a working routine until its actions and voice path have been tested.
