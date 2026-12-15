# Migration status and history

This is a sanitized project log. Dates record observations and actions, not a guarantee that the system still has the same state.

## December 2026

- Inventoried Home Assistant integrations, HomeKit bridges, Apple Home accessories, Alexa routines, and IFTTT and media dependencies.
- Documented desired behavior for lighting, fans, climate, media, feeding, seasonal reminders, and occupancy-related routines. Several capabilities need physical testing or decisions.
- Reloaded Bond after device changes. The owner confirmed that all three newly linked fans respond to speed controls in Apple Home. One fan light responds to Home on/off while the Bond app's control is reported not to work; the cause remains unknown.
- Updated Home Assistant Core to a security-fixed release and verified the running version, configuration check, and integration startup.
- Repaired two Synology backup destinations and enabled scheduled backups. A test backup completed to all selected destinations; copies read back from both NAS devices matched the local archive. A restore test has not been performed.
- Verified HA-MCP 9.5.0 in Home Assistant Container. The live connector uses the Home Assistant-managed tunnel and its loopback endpoint. The older standalone tunnel deployment has no running container.
- Checked a local Bluetooth adapter error: the fan integration uses a connected remote adapter. This did not include a physical control test; the separate pet fountain notification issue remains unresolved.
- Prepared a detailed local Home inventory. Some bridge matches and renamed accessories are inferred; Apple Home scene and Shortcut dependencies are not fully exported.

## Next work

1. Maintain backup recovery keys and retain old keys needed for existing archives.
2. Review Home scenes, automations, groups, and Shortcuts before changing bridge membership or accessory identities.
3. Reconcile Home's rooms and exposed controls; verify ambiguous matches.
4. Physically verify Bond light behavior and dimming before replacing existing smart bulbs.
5. Replace routines incrementally and test each one before retiring its Alexa path.
6. Review and import configuration and supporting tool code using the [import plan](import-plan.md).

A requested routine is not a working routine until its actions and voice path have been tested.
