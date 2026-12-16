# Alexa migration backlog

December 15, 2026 · Local working record

Use native Apple Home scenes for spoken and HomeView routines. A scene turns on a bridged momentary switch that runs a Home Assistant script. Use an appropriate native schedule or event trigger for background automations. Custom speech is optional. Keep working Alexa paths available until each replacement passes.

The live Alexa inventory contains **36 routines, 26 enabled and 10 disabled**. An existing HA script or similarly named Home scene is a starting point. Test behavior and dependencies before treating it as a replacement.

## 1. Verify and finish everyday scenes

| Enabled Alexa routine | Existing path and remaining work |
| --- | --- |
| Closet Lights | Apple Home **Closet** toggled both bulbs through HA, and Andrew confirmed “Siri, closet.” Test the same phrase with the other household member when available. |
| Start Work | Light and fan passed through Siri and HomeView via the bridged switch. Create and test the native scene. Add SiriusXM 1st Wave on the intended office output separately. |
| Office Lights | Existing Home scene and HA script. Trace the scene's switch identity and resolve the HA automation's overlapping direct and area toggles before accepting it. |
| Guest Room Lights, Gym Lights | Home scenes and HA scripts exist. Verify device targets and household phrases. |
| Bedside Lights, Kitchen Night Lights, Living Room Night Lights, TV Lights | Home scenes exist. Compare their accessory actions against Alexa and keep or revise the scenes according to the desired behavior. |
| Cleaning Lights | Home scene exists. Compare targets and defaults. Build **Cleaning Done** as a complementary routine and settle the office occupancy behavior. |
| Feed the Cats | A separate Siri Shortcut and an HA script already exist. Verify a native scene path using the existing Home trigger. Coordinate the physical test to avoid duplicate feeding. |

## 2. Build or complete the remaining voice routines

| Enabled Alexa routine | Work |
| --- | --- |
| Good Morning | An HA script exists. Verify the gradual lighting and climate behavior and add music when the playback path is known. Keep any personal briefing optional. |
| Get Ready for Bed | An HA script exists. Verify room targets, media stop and lighting. Handle optional media and speech separately. |
| Goodnight Announced | HA has a Goodnight script. Confirm the desired native Goodnight behavior, including lights, climate and sleep playback. Preserve timer safety. The separate Alexa Goodnight entry is disabled. |
| Warm Up the Car | An HA script exists. Verify the configured climate preset and observe a coordinated vehicle test before relying on a native scene. |
| Verify Connection | Decide whether a connectivity diagnostic is still wanted. Alexa currently combines volume, sound, a mobile notification and a fun fact. Design a small equivalent only if it has a household purpose. |

## 3. Replace or retire event-driven routines

| Enabled Alexa routines | Work |
| --- | --- |
| Guard Home Actions, Guard Away Actions, Startseite, Abwesend | Trace the mode changes, downstream device effects and occupancy simulation. Build native Arrive Home and Leave Home entry points where wanted. Keep occupancy or presence behavior separate until tested. |
| Morning Volume Bedroom, Morning Volume Kitchen | Determine whether the replacement audio outputs need scheduled volume presets. If so, use a schedule targeting the actual players. |
| Christmas Tree: Turned On | Trace the secondary device action that its power event triggers. Verify the HA Christmas Tree script and native scene, then add an event automation if the secondary action still matters. |
| Groundhog Day, Enable Light the Menorah Routine, Disable Light the Menorah Routine | Groundhog Day sets volume and starts music. The menorah enable and disable routines issue Alexa text commands. Replace the doorbell-event dependencies with explicit calendar or seasonal triggers after confirming dates, notifications, and playback. The actual Light the Menorah routine is disabled. |

## 4. Review disabled entries and other candidates

The ten disabled Alexa entries are Away Goodnight, Turn On the TV, Hydra: Turned On, Stop by the Way, Cat Boxes, Light the Menorah, Help, Goodnight, Turn Off the TV, and Cat Box Reminder. Keep them as reference and rebuild only behavior that is still wanted.

Outside the Alexa list, review **Cleaning Done**, the trash reminder, porch/doorbell lighting, and seasonal reminders or music. Check existing Home automations and personal shortcuts for overlap first. For music, compare the existing native HomePod scene and Home Assistant playback paths before adding another speaker control.

## Apple Home cleanup

Start with visibility and naming. Keep the bridged switches used by retained scenes, hide their individual tiles where supported, and verify HomeView after each change. Before removing an accessory or changing a bridge, check native scene and automation membership and any relevant Shortcut dependencies. Preserve access to the emergency reset outlet **TILSIT — LEAVE ON**.

Recommended build order: complete the Start Work scene, verify the already-present lighting scenes, then build Cleaning Done and finish the morning and bedtime routines. Run household voice tests separately from automation readback before retiring Alexa entries.

## Native scene verification

Start Work is now a saved and verified Apple Home scene. HomeKit execution took Jen’s desk lamp and the office fan from off to their configured states. A separate Music Assistant search returned no SiriusXM 1st Wave match.

| Scene | State readback |
| --- | --- |
| Closet | Both bulbs turned on and then returned to off. |
| Guest Room Lights | The wall lights and craft desk switch turned on and then returned to off. |
| Gym Lights | The gym light switch turned on and then returned to off. |
| Office Lights | Removed the duplicate direct Jen Desk action from the Home Assistant automation. The existing Office area action toggled Booth, Ceiling and Jen Desk once each and a second scene run restored their original power states. |
| Kitchen Night Lights | All five bulbs reported on at 20% after the saved scene ran. Their starting values already matched the scene. |
| Bedside Lights | Removed the retired bedroom fan-light group from the scene. Retest passed on all four remaining accessories. The three dimmable lamps were on at 15% and the headboard light was on. |
| Living Room Night Lights | Retest passed on all six individual targets, including the recovered living-room table lamp at 20%. Restored initial power and brightness. |
| TV Lights | Retest passed on all eleven individual targets, including the table lamp at 20%. Restored initial power and brightness. |

The owner confirmed that the bedroom fan bulbs are out of service. The living-room table lamp reported on and responded during the follow-up. Cleaning Lights was inspected alongside the other scenes. It still contains Andrew’s relocated desk bulb and an action that turns on the Hydra outlet. Review that membership as part of the deferred cleaning work.

A follow-up registry read confirmed that all three are TRÅDFRI bulbs and were enabled but unavailable at the time. The two bedroom bulbs went unavailable together on December 10. The living-room lamp went unavailable on December 11. Other TRÅDFRI lights responded during this audit, so these failures were narrower than the integration as a whole.
