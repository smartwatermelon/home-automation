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

## December 17 native scene migration

HomeClaw ROMANO read Start Work's one-action scene and the existing HA script path. HomeClaw ROMANO still exposes scene read and trigger actions. The installed HomeClaw CLI saved the three scenes below, and HomeClaw ROMANO read back one power-on action per scene. The existing bridged script switches retain their accessory IDs and have distinct `HA Invoke` names in House Controls.

| Routine | Connector and HA acceptance | Outstanding |
| --- | --- | --- |
| Good Morning | Wired the existing native wake-up scene in place. The HA automation now raises each light only if off or below its target. Two scene runs advanced both the script and automation timestamps, and the switch returned to Off. The low dresser lamp reached 76/255 after the 30-second transition. The brighter bedroom lamp and kitchen counters kept their levels. Restored test states and verified the readback. | Confirm any desired climate actions. HomePod Siri and HomeView checks requested. |
| Get Ready for Bed | Saved **Bed Prep**. Two scene runs advanced both HA timestamps and the bridge switch returned to Off. The dresser reached 20%, two bedroom lamps reached 15%, the cabinet stayed on, and the configured off targets reported off. A second pair of runs verified the Alexa-matched dining bulbs off and the kitchen sink and table lamps at 5%. Restored test states and verified the readback. | Confirm media-stop targets and any remaining unmapped Alexa actions. HomePod Siri and HomeView checks requested. |
| Goodnight Announced | Saved **Goodnight**. Two scene runs advanced both HA timestamps and the switch returned to Off. All 15 original off targets reported off. A second pair of runs verified the two Alexa-matched closet bulbs off. Restored test states and verified the readback. The live HA path had no playback action or sleep timer. | Confirm any desired climate and media-stop actions. The Alexa spotlight group has no confirmed HA mapping. HomePod Siri and HomeView checks requested. |
| Cleaning Lights | The enabled Alexa entry contains volume and speech actions. Replaced the native scene's 51 direct actions in place with one bridged script switch in House Controls. The HA script omits retired bulbs and the unavailable desk bulb, uses full supported brightness, and includes Hydra. A targeted script bridge reload published both cleaning switches. HomeClaw read back the saved scene and a fresh Off state after repeated execution. | Verify sustained TRÅDFRI bulb availability. HomePod Siri and HomeView checks requested. |
| Cleaning Done | Saved a one-switch native scene. The HA script applies the live Bedside, Kitchen Night, and Living Room Night light settings, turns Hydra, dining, closet, and downstairs lights off, and turns off the office lights only on confirmed vacancy. Both scene runs advanced the HA script timestamp. The occupied office was left as set by Cleaning Lights. HomeClaw confirmed the switch returned to Off. A complete post-adjustment cycle reached all configured targets. The repeat cycle encountered unavailable TRÅDFRI fan bulbs. | Verify a vacant-office run and repeat once the affected bulbs are reachable. HomePod Siri and HomeView checks requested. |

The 26 enabled Alexa routines remain available. Their migration status is grouped below.

| Status | Enabled Alexa routines |
| --- | --- |
| Previously verified lighting or control path | Closet Lights, Start Work, Office Lights, Guest Room Lights, Gym Lights, Bedside Lights, Kitchen Night Lights, Living Room Night Lights, TV Lights |
| December 17 build | Cleaning Lights, Good Morning, Get Ready for Bed, Goodnight Announced. Cleaning Done is a new companion scene. |
| Household decision or coordinated test | Verify Connection, Feed the Cats, Warm Up the Car |
| Deferred background or seasonal follow-up | Guard Home Actions, Guard Away Actions, Startseite, Abwesend, Morning Volume Bedroom, Morning Volume Kitchen, Christmas Tree: Turned On, Groundhog Day, Enable Light the Menorah Routine, Disable Light the Menorah Routine |

Siri announcements, briefings, and new playback are deferred.

At 12:11 p.m. Pacific, the owner asked to pause light testing and run Cleaning Lights. The saved scene ran through HomeClaw ROMANO, and HA reported all 26 configured targets on, including the recovered dining and closet bulbs and Hydra. The lights were left in that state. Good Morning and Goodnight now select the existing Ecobee Home and Sleep presets, respectively. Live preset transition tests are pending with light testing paused. The owner will try Siri and HomeView and coordinate a vacant-office check later.

### December 17 follow-up

- After cleaning, ran Cleaning Done once. HA confirmed Hydra, both dining bulbs, and both closet bulbs off. The office sensor reported occupied. Household verification and a naturally vacant office test remain pending. The owner reported flicker during earlier repeated whole-house tests.
- Exercised the configured Ecobee actions directly in HA without running the lighting scenes. Sleep reported 59°F, Home reported 66°F, and resuming the schedule returned to Home at 66°F. Full scene testing with the preset actions and the media-stop decision are pending.
- Traced **Christmas Tree** through its existing scene and HA toggle script. The accent sync runs on tree-plug changes. HA history also identified Cleaning Lights and Cleaning Done as separate commands to the accent light while the plug remained on. Cleaning scripts now control the accent only when the tree plug is confirmed off.
- Updated Technicolor Christmas to paint the existing jewel-tone palette before starting Morph. HA reported saturated color with the effect running, and it continued reporting saturated color during a deliberate effect stop. Restarted Morph and left the prelit tree powered throughout. The test establishes the static color fallback during a controlled stop. The reported delayed white reset and its cause still need observation.

The owner visually confirmed the LIFX looked right after the change. The reported fallback to white may take about an hour. That timing is approximate, and recurrence after the change remains unverified.

#### Christmas Tree accent LIFX Luna

**December 19 status:** The Luna is unplugged after the bright-white recurrence. Accent sync is disabled, and both Cleaning scripts omit it. Christmas Tree still controls the separate Kasa plug. The configuration below records the prior Luna setup for recovery.

The accent is a LIFX Luna matrix light, firmware 4.200 as read on December 18. HA integrates it over the local network as `light.living_room_christmas_tree_accent_light`. The tree's separate Kasa switch is `switch.living_room_christmas_tree`. Moving the Luna to the office for testing does not change its HA entity or its normal under-tree role.

| Control | Current path |
| --- | --- |
| Apple Home and Siri | **Christmas Tree** sets **Toggle Christmas Lights** to On in House Controls. The HA script invokes `automation.christmas_tree`, which toggles the Kasa plug. |
| Accent follows the plug | `automation.christmas_tree_accent_light_sync` runs `script.technicolor_christmas` when the plug turns On, and turns off the Luna when the plug turns Off. The Luna retains its own power supply. |
| Color and brightness | `script.technicolor_christmas` uses `lifx.paint_theme` to paint the seven jewel tones at 40%, then starts `lifx.effect_morph` with the same palette and a five-second speed. The script completes after applying those settings. Morph continues on the fixture. |
| Cleaning | Cleaning Lights and Cleaning Done leave the Luna alone while the Kasa plug is powered. |
| Legacy Alexa | **Christmas Tree: Turned On** sends a mode and 30% brightness to the older accent target. The Luna passed the longer run and normal tree transition. The legacy routine is ready for a reversible disable, followed by one normal tree-cycle regression. |

The owner's edited script rejected a space-separated `zones` list, and both of its palette actions still requested 100% for each color. The current version removes that write and the hourly repeat. Palette entries are hue, saturation, brightness, and Kelvin. Set brightness in both palette actions so the static colors and Morph use the same level. [HA Morph action](https://www.home-assistant.io/actions/lifx.effect_morph/)

For a live check, read HA's LIFX integration diagnostics for the Luna and inspect `tile_colors` and the firmware `effect` field. The HA light card exposes one reported color. In this installation it showed zero brightness while the owner could see moving colors. The owner confirmed 40% looks right. The office run stayed at 40% on its 31 lit pixels through the 78-minute check. Back under the tree, the normal Apple Home scene turned both devices Off, then turned both On and resumed the 40% Morph. The [progress ledger](2026-12-17-migration-progress.md#december-18-observed-luna-run) has the exact run times and config hash.

On resuming, executed the saved **Goodnight** and **Good Morning** scenes through HomeClaw ROMANO. Both advanced their HA script and automation timestamps. Ecobee reported Sleep at 59°F and then Home at 66°F. Both scene switches returned to Off. Restored the test lights and verified their original power and brightness. Resumed the Ecobee schedule and read back Home at 66°F. The office occupancy sensor still reported occupied, so a live vacant-office check remains pending.

The enabled Alexa **Christmas Tree: Turned On** routine still sends a 30% mode-setting command to an older Alexa accessory. The current HA tree sync targets the LIFX accent directly. No change was made to Alexa. Home Assistant still reported Morph and saturated color during the check.

### Bedtime playback

Bed Prep and Goodnight now call the same queued HA script after their existing actions. It targets active media-player entities throughout the house, including paused players that support Stop. It uses Pause for active players that only support Pause. After a bounded wait for playback to settle, it replaces the Bedroom HomePod queue with the requested audio.

- **Bed Prep** uses the existing Music Assistant Spa Radio library entry at 10% speaker volume. A source test on the Bedroom HomePod reported playing.
- **Goodnight** uses a 74:40 pink-noise track at 5% speaker volume. Music Assistant returned “media item could not be found” for the Apple Music catalog result, and the direct CC0 Freesound source played successfully. The track ends naturally without a delayed command that could stop later playback. [Pink noise by Tealc166](https://freesound.org/people/Tealc166/sounds/348765/)
- Both source tests were stopped and the Bedroom HomePod volume was restored. In the authorized live handoff test, Bed Prep stopped audible office playback and started Spa Radio on the Bedroom HomePod at 10%. Goodnight replaced it with the 74:40 pink-noise track at 5% and selected Ecobee Sleep at 59°F. During each test, the bedroom was the only endpoint reporting active playback. Some stopped endpoints reported Paused, retaining their playback sessions. Both HA script chains advanced and their Apple Home switches reset to Off. Restored the test lights, Bedroom HomePod idle state and 20% volume, Ecobee schedule, and the prior Office HomePod playback. HomePod Siri and HomeView household checks are still pending.

### Combined scene regression

Ran all five saved scenes through HomeClaw ROMANO and checked HA readback after each. Cleaning Lights reached 25 targets with the active Christmas accent left in Morph. Cleaning Done reached all 22 non-office targets. Good Morning reached all six lighting targets and Home. Bed Prep reached all 20 configured lighting targets, paused office playback, and started Spa Radio. Goodnight reached all 17 configured off targets, selected Sleep, and replaced Spa Radio with pink noise. Fresh reads showed all five bridge switches Off. Restored the test light states, Bedroom HomePod volume and idle state, Office HomePod playback, and Ecobee schedule. No test-light restore mismatches remained.

The owner deferred the vacant-office branch while working. HomePod Siri and HomeView each require a test on the actual device. Connector execution verifies the saved Apple Home scene and downstream behavior.

### Office HomePod Siri verification

Used macOS `say` through MIMOLETTE's built-in speakers next to the Office HomePod. The owner confirmed all five commands appeared to work and observed the status change in the Apple Home dashboard. Each short phrase after “Hey Siri” advanced its expected HA script timestamp, in order: Cleaning Lights, Cleaning Done, Good Morning, Bed Prep, and Goodnight. HomeClaw's scene execution timestamps did not change for these Siri invocations, so the checks establish the voice-to-HA behavior without identifying whether Siri resolved a scene or its bridged control. The scene/switch paths were independently verified through HomeClaw ROMANO.

Restored and verified the light states, Bedroom HomePod idle state and volume, Office HomePod playback, and Ecobee Home preset. HomeView and the vacant-office branch remain deferred at the owner's request.

### Feed Cats and vehicle climate

- Saved and read back **Feed Cats**, a native scene with one On action for the existing **Trigger Cat Feeders** switch in House Controls. A live accessory read verified that the switch maps to `script.feed_the_cats` and is currently Off. The HA automation sends one portion to each feeder. The scene was not run during setup. Verify one scheduled feeding and the switch reset before deleting the original Shortcut.
- **Warm Up the Car** already has a bridged HA script switch in House Controls. The Alexa routine requests Kia climate at 72°F. HA currently reports the EV6 climate Off with a 72°F target. The existing HA automation checks that target before issuing remote start. No native scene exists under the current routine name, and no vehicle command was sent during the review.

Feed Cats live test. “Hey Siri, Feed Cats” returned web results and left the HA script timestamp unchanged. The subsequent direct HomeClaw scene run at 2:40 p.m. Pacific ran the HA script once. Both feeder sensors reported one On → Off cycle, and the momentary switch reset to Off. The Home scene works. Test an explicit Siri phrase such as “Turn on Feed Cats” at a scheduled feeding before retiring the Shortcut.

Warm Up the Car live test. Triggered the existing Home Controls switch once with the owner watching the Kia app. At 2:59:52 p.m. Pacific HA ran the script and passed its 72°F guard, then pressed the Kia remote-start button. The automation finished and the Home switch reset to Off. HA changed from climate Off to Heat/Cool at 72°F about 12 seconds after the trigger. No stop command was sent during the test.

The owner confirmed the Kia app showed climate running, cabin heat set to 72°F, and doors locked. This completes the existing Apple Home switch's vehicle climate test. A separate native scene has not been created.

### Next migration batch

- **Warm Car** is a saved native Home scene with one action targeting the previously verified Kia climate switch. Renamed the switch to **HA Invoke Vehicle Climate**, preserving its accessory ID, and verified the saved scene through HomeClaw ROMANO. The EV6 was already running at 72°F, so a second remote start was not sent.
- **Morning Speaker Volume** replaces the two legacy daily 3:15 a.m. volume routines. Each target is checked separately. During a forced action test, the playing Bedroom HomePod stayed at 5% while idle Kitchen HomeView reached 30%. A second run with both idle set both to 30%. Restored both volumes to their prior 20% and stopped the temporary playback.
- Previously unused **Arrive Home** and **Leave Home** scenes now have one action each, targeting new HA script switches in House Controls. The manual scenes resume or set Ecobee Away and turn the global Wyze notification switch off or on. Location triggers and lighting simulation are separate work.
- Both **Gym Apple TV** controls map to distinct HA media-player entities with the same display name. Checked all 27 Home scene/action sets visible at the time and found neither accessory UUID referenced. Check any personal Shortcut or other consumers and choose the canonical HA entity before pruning.
- A fresh check more than an hour after repainting the Christmas accent still showed Morph and saturated color. The delayed-white failure has not recurred in HA readback during this window.

### Manual modes and seasonal routines

- Leave Home changed Ecobee to Away at 62°F and enabled the verified global Wyze notification switch. Arrive Home resumed Ecobee at 66°F and disabled global Wyze notifications, restoring the original state. Both scene switches returned to Off. The owner chose manual scenes only. The location triggers were previewed without being created, and occupancy simulation remains a separate decision.
- Jewish Calendar is configured for the household location and Pacific time. HA's yearly calendar returned eight daily Chanukah entries for the next observance, December 25, 2027 through January 1, 2028. **Chanukah Sunset Reminder** checks the following local date at sunset, so the next reminder window is December 24–31, 2027. Tested both window boundaries and a current off-season execution. The latter stopped before creating a reminder. The current delivery is an HA notification. There is no registered HA mobile push recipient.
- **Groundhog Day** should play Sonny & Cher's “I Got You Babe” at 6:00 a.m. Pacific on February 2. The Alexa routine uses the bedroom speaker at 10% and Amazon Music. Music Assistant returned multiple Apple Music catalog hits but failed playback by both track URI and title/artist. Apple Home on macOS allows selecting the Bedroom HomePod and explicitly requires the iPhone or iPad Home app to select the track. No Groundhog Day scene or schedule was saved. The legacy path remains enabled.
- **Network Check** is a native scene pointing to the HA diagnostic script. It refreshes an external ICMP probe and reports that result separately from the router WAN link. Siri ran the script and HA produced a notification reading both up/reachable. Music Assistant accepted announcement calls for seven reachable speakers, but the owner did not hear the spoken result in the office, so audible delivery is unresolved. Apple Intercom is being tested separately. HA's Google Translate TTS also needs internet access to generate uncached speech, so it cannot be the sole channel for reporting an outage.

### Speech follow-up

| Routine | Speech to consider or retain |
| --- | --- |
| Network Check | Result spoken over Apple Intercom, plus a phone notification if available. |
| Chanukah Sunset Reminder | Sunset Intercom announcement in addition to the reminder. |
| Thursday trash and Feed Cats | Track the earlier Intercom reminders separately from the native action that dispenses food. Confirm whether a feeding confirmation or a scheduled spoken reminder is wanted. |
| Good Morning | Legacy time, date, weather, air quality, and calendar briefing. Decide which details to retain before adding speech. |
| Bed Prep and Goodnight | Legacy bedtime announcements and tomorrow's calendar/weather briefing. The music and sleep noise already have independent playback paths. |
| Home/Away and Cleaning Lights | Legacy mode and cleaning announcements. Confirm whether these status messages still matter after the native behavior is established. |

Native Intercom was tested separately from the diagnostic scene, using MIMOLETTE to speak “Hey Siri, Intercom” followed by the diagnostic text. The owner heard Siri’s prompt and ding, then confirmed the message reached the other HomePods. The originating Office HomePod, phone, and Macs did not receive the message. This verifies manual Intercom delivery to the other HomePods. It does not connect Intercom to the HA diagnostic scene. No Home Assistant Companion app is required for the manual Apple Home scenes.
