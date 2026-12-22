# Milestone 1 — Apple Home bridge cleanup

**DONE · December 22, 2026**

Home Assistant retains the underlying integrations. Apple Home exposes the controls needed for daily use, scenes and automations. Apple-native accessories remain in Apple Home.

## Changes on December 21

The rollout started with a single TV. The bridge cleanup removed duplicate Music Assistant controls and reduced ungrouped vehicle telemetry while retaining vehicle controls, alerts and grouped controls. The eight HomeKit configuration entries kept their identities.

## Acceptance record

| Check | Observed result |
| --- | --- |
| Apple Home inventory | 194 entries before and 135 after. All 135 retained IDs existed in the baseline. The 59 removals count inventory entries, not physical devices. |
| Dependencies | All 29 scene IDs and four automation IDs matched the baseline. All 12 group definitions matched, including their members. |
| HomeView | The Network Check scene ran from HomeView. The Home Assistant trace reached the final action and finished. |
| Scheduled lighting, December 22 | Home Assistant history showed both lights switching on within one minute of the expected solar offset. Both switched off after the configured interval, within three seconds of the target duration. |

The scheduled check verified power transitions. It did not measure brightness or color. Matching IDs alone cannot verify every voice command or personal Shortcut.

## Repeat or roll back

Before changing exposure again, capture current bridge filters and compare the affected accessories against scene actions, groups, automations and personal Shortcuts. Change one bridge at a time. Compare inventories and check a normal scheduled run in Home Assistant history.

If a required control disappears, restore its previous inclusion on the same bridge from the private snapshot. Verify the room, group membership and dependent actions before continuing. Keep the original pairing intact.

Raw inventories, bridge settings, action lists and traces stay private under the [data policy](data-policy.md). The [Alexa-off trial](migration-status.md#next-work) remains reversible. This milestone leaves fallback access in place.
