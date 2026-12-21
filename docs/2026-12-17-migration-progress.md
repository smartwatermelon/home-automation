# Alexa migration progress ledger

December 17, 2026 · Private local working record

Goal and prior evidence are in the [goal](2026-12-17-migration-goal.md), [review](2026-12-17-migration-review.md), [handoff](2026-12-17-migration-handoff.md), and [backlog](alexa-migration-backlog.md). Keep this ledger out of commits and public refs.

## Live inventory and test status

- Alexa returned 36 routine registrations, 26 enabled, and 94 smart-home entries (83 skill-sourced and 11 AAA). Registrations include virtual endpoints and groups. Endpoint sources establish which integrations are represented, but cannot establish every enabled skill or commissioned Matter bridge.
- HA returned 204 device-registry records across five pages, with associated entities including disabled registry entries. These counts include services and duplicates. Classification and physical verification are separate gates.
- Apple Home shows two bridged Gym Apple TV accessories. HA reports `media_player.gym_apple_tv` unavailable and `media_player.gym_gym_apple_tv` off with its remote on. Both Home records report reachable, which does not establish downstream control. The HA search also found **Wake Gym TV through Apple TV**. Check exact entity references and stage a functional test before changing exposure.
- HA name/config search found zero Atomi matches. Still check vendor identity and device registry matches before concluding there is no integration.
- The MIMOLETTE Shortcuts CLI enumerated 25 shortcuts, including **deprecated Feed the Cats**, **Trash Alert**, **Take out the trash**, and **Cat Boxes**. The CLI list does not cover personal automation consumers or other household accounts. The deprecated feeding Shortcut is retained pending native voice acceptance and dependency review.
- The emergency reset outlet has not been toggled. No automation, scene, bridge, or Alexa registration changes have been made in this session as of this inventory pass.

## Acceptance and cutover gates

### Lighting conversion batch

Created and read back `script.invoke_bedside_lighting`, `script.invoke_kitchen_night_lighting`, `script.invoke_living_room_night_lighting`, and `script.invoke_tv_lighting`. These preserve the saved Apple Home brightness, power, and color temperature settings. The TV and Living Room Night paths preserve their differing China Cabinet power settings. Original scene actions and IDs are recorded below for rollback.

The existing Script bridge options include the entire script domain with no entity exclusions. A targeted reload published the four switches on the paired bridge. HomeClaw assigned them to House Controls. CLI dry runs resolved each current scene ID to one power-on action against its new switch. The paired bridge and its filter were retained.

**Bedside Lights** now has one saved action against HA Invoke Bedside Lighting, with the original scene ID preserved. Direct scene invocations at 15:53:49 and 15:54:07 Pacific advanced the HA script at 15:53:49.358 and 15:54:07.511. Both bedside bulbs and the dresser reported 15%, and the headboard reported On. The bedside bulbs reported 2710 K after commanding the existing 370 mired setting as 2703 K. Their initial readback was 2702 K. Both HomeKit invocations reset to Off, but the second still read On at 15:54:16 and was Off by 15:54:32. This measures the reset observation window, not the exact reset time. The HA script itself was already Off at both early reads. Spoken routing and precise per-invocation trace counts are open.

The Gym wake automation explicitly targets `media_player.gym_gym_apple_tv` via HDMI-CEC. Its Off state and sibling remote On were last reported two days earlier, so a live wake/readback test is still needed. The alternate media player was unavailable and exact-reference search found no saved HA config consumer. HA also has one loaded IFTTT Webhook configuration and one ignored, unloaded Matter discovery entry. Neither result establishes the upstream account inventory.

### Direct lighting acceptance

Each row records two direct HomeClaw scene invocations, two finished HA traces, and device-state readback at the expected power and brightness. Each script had exactly two retained runs, one per invocation. Timestamps are UTC on December 17.

| Scene | HA trace starts | Off confirmed |
| --- | --- | --- |
| Bedside Lights | 23:53:49.357, 23:54:07.511 | 23:53:59.482, 23:54:32.379 |
| Kitchen Night Lights | 23:54:58.380, 23:55:14.482 | 23:55:12.135, 23:55:28.156 |
| Living Room Night Lights | 23:55:33.694, 23:55:49.413 | 23:55:47.186, 23:56:03.323 |
| TV Lights | 23:56:09.169, 23:56:21.927 | 23:56:19.650, 23:56:35.485 |

The kitchen, living room, and dining test snapshot restored all 11 target states and matching reported brightness and color temperatures. The temporary snapshot was deleted after restoration. Switch reset timing was slower than script completion and was confirmed by polling. Voice and rapid back-to-back spoken runs still need acceptance.

The Start Work accessory was renamed **HA Invoke Work Mode** in Apple Home to resolve its exact collision with the scene name. HomeClaw read back the original scene and accessory IDs with the new switch name and one On action. The HA entity remains `script.start_work`. Goodnight also has the built-in **Good Night** near-match. Include that phrase in voice acceptance before changing a familiar routine name.

### Background schedule parity

- Both Alexa volume resets use daily 03:15 America/Los_Angeles and set 30%. HA uses the same local time and volume, with the agreed per-speaker idle guards. Pacific is the running HA timezone. The prior idle/playing functional tests cover the guard. Observe the next natural firing in the Alexa-off trial.
- The enabled HA tree sync uses native power-state triggers for both On and Off. The legacy Alexa routine had an On-only trigger. The replacement applies the current accent effect while preserving the intended Off behavior. Retain the old event until overlap and outage acceptance are ready.
- The enabled Chanukah automation uses local sunset and tomorrow's Hebrew calendar event. The disabled Alexa sunset routine contains both announcement and mobile push. The current HA action only posts a local notification. The two enabled Alexa IFTTTrigger routines switch the legacy sunset routine on and off. Phone and Intercom decisions remain open.
- Live Jewish Calendar data returns eight consecutive all-day Chanukah events from December 25, 2027 through January 1, 2028. The configured tomorrow-date test therefore selects the eight Pacific sunsets December 24–31, 2027. Read-only calls to the same HA calendar service used by the automation confirmed its actual payload contains plain ISO date strings. The first and eighth sunset windows passed the stored selector, and adjacent sunsets on both sides did not. No live notification was sent during this boundary check.

### Bridge rollback filters and required dependency candidates

These are the live filters before any thinning. Script and Light remain broad. The required exposure candidates below cover saved actions, hidden automation actions and native groups. They do not establish household manual control, HomeView, or personal automation coverage.

| Bridge | Current mode and filter |
| --- | --- |
| HASS Bridge:  Living Room AVR (Denon AVR S720W) | accessory `{"exclude_domains":[],"exclude_entities":[],"include_domains":[],"include_entities":["media_player.living_room_denon_avr_s720w"]}` |
| HASS Bridge: Script | bridge `{"exclude_domains":[],"exclude_entities":[],"include_domains":["script"],"include_entities":[]}` |
| HASS Bridge: Light | bridge `{"exclude_domains":[],"exclude_entities":[],"include_domains":["light"],"include_entities":[]}` |
| HASS Bridge: Multi | bridge `{"exclude_domains":[],"exclude_entities":[],"include_domains":["cover","fan","input_boolean","lock","media_player","person","scene","valve"],"include_entities":["climate.basement_my_e3lite","climate.carport_omnimvr3_climate","sensor.basement_guest_room_temperature","sensor.bedroom_bedroom_temperature","sensor.closet_closet_temperature","sensor.office_office_temperature","binary_sensor.basement_guest_room_occupancy","binary_sensor.bedroom_bedroom_occupancy","binary_sensor.closet_closet_occupancy","binary_sensor.office_office_occupancy","sensor.office_airnow_pm10","sensor.office_airnow_pm2_5","sensor.basement_my_e3lite_humidity","sensor.basement_my_e3lite_temperature","binary_sensor.kitchen_cat_feeder_alpha_feeding","binary_sensor.kitchen_cat_feeder_bravo_feeding","binary_sensor.kitchen_refrigerator_door","binary_sensor.kitchen_refrigerator_power_saving_mode","binary_sensor.kitchen_refrigerator_sabbath","binary_sensor.office_wi_fi_hub_connected","binary_sensor.back_yard_back_tree_fault","binary_sensor.closet_ting_fire_sensor_electrical_fire_hazard","binary_sensor.closet_ting_fire_sensor_fire_hazard","binary_sensor.closet_ting_fire_sensor_frozen_pipe_risk","binary_sensor.closet_ting_fire_sensor_learning_mode","binary_sensor.closet_ting_fire_sensor_power_outage","binary_sensor.closet_ting_fire_sensor_power_quality_hazard","binary_sensor.closet_ting_fire_sensor_utility_fire_hazard","binary_sensor.front_yard_front_trees_fault","binary_sensor.front_yard_front_yard_sprinkler_fault","binary_sensor.carport_omnimvr3_battery_preconditioning","binary_sensor.carport_omnimvr3_charging","binary_sensor.carport_omnimvr3_defroster","binary_sensor.carport_omnimvr3_door_front_left","binary_sensor.carport_omnimvr3_door_front_right","binary_sensor.carport_omnimvr3_door_rear_left","binary_sensor.carport_omnimvr3_door_rear_right","binary_sensor.carport_omnimvr3_engine","binary_sensor.carport_omnimvr3_hood","binary_sensor.carport_omnimvr3_hvac","binary_sensor.carport_omnimvr3_locked","binary_sensor.carport_omnimvr3_plugged_in","binary_sensor.carport_omnimvr3_rear_window_heater","sensor.carport_omnimvr3_set_temperature","binary_sensor.carport_omnimvr3_side_mirror_heater","binary_sensor.carport_omnimvr3_steering_wheel_heater","binary_sensor.carport_omnimvr3_tire_pressure_all","binary_sensor.carport_omnimvr3_trunk","binary_sensor.office_romano_security_status","binary_sensor.office_berkswell_security_status","switch.deck_deck_plug","switch.basement_3317_litter_box_cam_power","switch.kitchen_3317_kitchen_cam_power","switch.living_room_3317_front_door_cam_power","switch.carport_omnimvr3_charging","switch.carport_omnimvr3_front_defrost_with_climate","switch.carport_omnimvr3_rear_defrost_with_climate","switch.basement_my_e3lite_auxiliary_heat_only","switch.office_dynanode","select.kitchen_refrigerator_fresh_air_filter","select.carport_omnimvr3_steering_wheel_heat_with_climate","button.carport_omnimvr3_remote_start"]}` |
| HASS Bridge: Switch | bridge `{"exclude_domains":[],"exclude_entities":[],"include_domains":[],"include_entities":["switch.living_room_china_cabinet","switch.living_room_hydra","switch.deck_deck_plug_deck_plug_1","switch.deck_deck_plug_deck_plug_2","switch.bedroom_bedroom_headboard_light","switch.front_yard_wyze_plug_outdoor_carport_plug_1","switch.front_yard_wyze_plug_outdoor_side_yard_plug_1","switch.basement_gym_light","switch.gym_gym_fans","switch.guest_room_guest_room_craft_desk","switch.office_booth_fan","switch.front_yard_wyze_plug_outdoor_carport_plug_2","switch.front_yard_wyze_plug_outdoor_side_yard_plug_2","switch.basement_3317_litter_box_cam_motion_detection","switch.basement_3317_litter_box_cam_notifications","switch.front_porch_3317_doorbell_cam_notifications","switch.kitchen_3317_kitchen_cam_motion_detection","switch.kitchen_3317_kitchen_cam_notifications","switch.living_room_3317_front_door_cam_motion_detection","switch.living_room_3317_front_door_cam_notifications","switch.office_wyze_notifications","switch.living_room_christmas_tree"]}` |
| HASS Bridge: Robovac | bridge `{"exclude_domains":[],"exclude_entities":[],"include_domains":[],"include_entities":["vacuum.dining_room_dining_robovac","vacuum.basement_laundry_robovac"]}` |
| HASS Bridge: Gym TV | accessory `{"exclude_domains":[],"exclude_entities":[],"include_domains":[],"include_entities":["media_player.gym_lg_webos_tv_55ef9500_ua"]}` |
| HASS Bridge: Living Room TV | accessory `{"exclude_domains":[],"exclude_entities":[],"include_domains":[],"include_entities":["media_player.living_room_lg_webos_tv_oled55c2pua"]}` |

| HomeKit bridge name | Verified HA serial mapping for saved action or group |
| --- | --- |
| HASS Bridge 15 | `button.carport_omnimvr3_remote_start`, `climate.basement_my_e3lite`, `switch.basement_3317_litter_box_cam_power`, `switch.carport_omnimvr3_front_defrost_with_climate`, `switch.carport_omnimvr3_rear_defrost_with_climate`, `switch.kitchen_3317_kitchen_cam_power`, `switch.living_room_3317_front_door_cam_power` |
| HASS Bridge AX | `light.bedroom_andrew_light`, `light.bedroom_dresser_light`, `light.bedroom_jen_light`, `light.closet_closet_fan_light_1`, `light.closet_closet_fan_light_2`, `light.dining_room_dining_room_fan_light_1`, `light.dining_room_dining_room_fan_light_2`, `light.front_porch_front_porch_light_1`, `light.front_porch_front_porch_light_2`, `light.kitchen_kitchen_counter_light_1`, `light.kitchen_kitchen_counter_light_2`, `light.kitchen_kitchen_counter_light_3`, `light.kitchen_kitchen_sink_light`, `light.kitchen_kitchen_table_light`, `light.living_room_living_room_table_lamp`, `light.living_room_stereo_cabinet_lamp` |
| HASS Bridge ET | `script.arrive_home`, `script.christmas_tree`, `script.cleaning_done`, `script.cleaning_lights`, `script.closet_lights`, `script.dining_room_lights`, `script.feed_the_cats`, `script.get_ready_for_bed`, `script.good_morning`, `script.goodnight`, `script.guest_room_lights`, `script.gym_lights`, `script.invoke_bedside_lighting`, `script.invoke_kitchen_night_lighting`, `script.invoke_living_room_night_lighting`, `script.invoke_tv_lighting`, `script.leave_home`, `script.office_lights`, `script.start_work`, `script.verify_connection`, `script.warm_up_the_car` |
| HASS Bridge YS | `switch.basement_3317_litter_box_cam_motion_detection`, `switch.basement_3317_litter_box_cam_notifications`, `switch.bedroom_bedroom_headboard_light`, `switch.deck_deck_plug_deck_plug_1`, `switch.deck_deck_plug_deck_plug_2`, `switch.front_yard_wyze_plug_outdoor_carport_plug_1`, `switch.front_yard_wyze_plug_outdoor_carport_plug_2`, `switch.front_yard_wyze_plug_outdoor_side_yard_plug_1`, `switch.front_yard_wyze_plug_outdoor_side_yard_plug_2`, `switch.kitchen_3317_kitchen_cam_motion_detection`, `switch.kitchen_3317_kitchen_cam_notifications`, `switch.living_room_3317_front_door_cam_motion_detection`, `switch.living_room_3317_front_door_cam_notifications`, `switch.living_room_china_cabinet` |

Three dependencies did not expose an HA entity serial in the refreshed read. Retain Bedroom Fan Lights 1 and 2 and the OMNIMVR3 Charging group member until mapped and reviewed. Preserve the lights associated with the household's Living Room Lights control while its presentation is reconciled below. The Script bridge's 21 mapped scene triggers are the known floor for that bridge. Check the other House Controls entries for direct household use before removal.

### Remaining gates

- Coordinate a normal feeding for the Feed Cats voice test, an idle-climate Warm Car run with owner observation, and a naturally vacant office for Cleaning Done. Check execution timestamps before any retry of feeding or climate.
- Measure command-end to first visible effect and HA execution time on each in-use HomePod. Record listener, responder, audible feedback, and whether the saved scene timestamp or only the HA path advanced.
- Confirm optional occupancy simulation and phone delivery expectations separately from the already-decided manual home modes and working bedtime audio.
- Before changing bridge filters, resolve HomeView and personal Shortcut dependencies, retain the emergency outlet, and verify Alexa-independent recovery without a power cycle. Run reversible Alexa-off acceptance before seeking retirement approval.

## Audio follow-up

| Item | Remaining test or decision |
| --- | --- |
| Start Work SiriusXM | Restore 1st Wave on the intended office output once a playable source is available. Core lighting and fan already passed. |
| Groundhog Day | A mobile Home editor can select scene media. Verify actual playback on the bedroom speaker before scheduling it for February 2 at 6:00 a.m. Pacific. Music Assistant URI and title playback failed. |
| Network Check | HA has a written result. The announcement call returned success without audio heard from the Office HomePod. Test speech from the listening HomePod and decide phone delivery separately. |
| Chanukah | Sunset date logic and HA notification exist. Native Intercom reached other HomePods, with no verified HA invocation or phone delivery. |
| Legacy briefings and reminders | Review trash, cat reminders, morning and bedtime briefings, and mode and cleaning acknowledgments for wanted content. Preserve the tested bedtime media. |

## Live Alexa routine definitions and dispositions

All 36 detail reads succeeded. Five transient failures cleared on sequential retry. Nested nodes below retain the configured grouping and order. Unresolved opaque target IDs remain visible for dependency reconciliation.

| Routine | Enabled | Trigger and parameters | Ordered actions | Disposition |
| --- | --- | --- | --- | --- |
| x cleaning lights | Yes | CustomUtterance {"utterance":"cleaning lights","utterances":["cleaning lights"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, cleaning lights."}) | Cleaning Lights, prior direct HA and Office voice pass |
| away goodnight | No | AbsoluteTimeSchedule {"schedule":{"@type":"RRULE","triggerTime":"221500","triggerTimes":["221500"],"timeZoneId":"America/Los_Angeles","recurrence":"RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=SU,MO,TU,WE,TH,FR,SA"},"customer":{"@type":"ac:Person"}} | SerialNode (ParallelNode (Alexa.SmartHome.Batch {"target":"Living Room","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"groupId":"Office"}} → Alexa.SmartHome.Batch {"target":"Bedroom","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"groupId":"Kitchen"}} → Alexa.SmartHome.Batch {"target":"Kitchen Counter Lights","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"groupId":"Dining Room"}} → Alexa.SmartHome.Batch {"target":"Gym","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Closet","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Front Porch","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Front Yard","operations":[{"type":"turnOff"}]} → Alexa.Notifications.SendMobilePush {"notificationMessage":"away goodnight 9","title":"Amazon Alexa"}) → Alexa.System.Wait {"waitTimeInSeconds":3600} → ParallelNode (Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"includeList":["Spot Light 1","Spot Light 2","Spot Light 3","Spot Light 4"]}} → Alexa.Notifications.SendMobilePush {"notificationMessage":"away goodnight","title":"Amazon Alexa"})) | Disabled reference |
| x kitchen night lights | Yes | CustomUtterance {"utterance":"Kitchen night lights"} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, kitchen night lights."}) | Kitchen Night Lights, prior direct pass, conversion pending |
| goodnight announced | Yes | CustomUtterance {"utterance":"goodnight","utterances":["goodnight"]} | SerialNode (Alexa.DeviceControls.Stop {"devices":[{"deviceSerialNumber":"ALEXA_ALL_DSN"}],"isAssociatedDevice":false} → Alexa.Sound {"deviceSerialNumber":"Bedroom CRU","soundStringId":"med_ui_success_generic_1-1"} → AlexaAnnouncement {"expireAfter":"PT5S","content":[{"display":{"title":"Alexa Routines","body":"goodnight, ding ding ding ding"},"speak":{"type":"text","value":"goodnight, ding ding ding ding"}}],"target":{}} → ParallelNode (Alexa.SmartHome.Batch {"target":"Gym","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"groupId":"Living Room"}} → Alexa.SmartHome.Batch {"target":"Front Porch","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Carport","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Front Yard","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Office","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"groupId":"Kitchen"}} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"includeList":["d82d878f-3a17-4a39-b022-5901b90241fe","Closet Fan Light 1","Closet Fan Light 2"]}} → Alexa.SmartHome.Batch {"target":"Kitchen Counter Lights","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Guest Room","operations":[{"type":"turnOff"}]} → Alexa.Speak {"deviceSerialNumber":"Bedroom CRU","textToSpeak":"Andrew, did you lock the doors?"}) → Alexa.Speak {"deviceSerialNumber":"Bedroom CRU","textToSpeak":"Jen, did you turn off the downstairs lights?"} → Alexa.GoodNight.Play {"deviceSerialNumber":"Bedroom CRU"} → ParallelNode (Alexa.SmartHome.Batch {"target":"Bedroom","operations":[{"type":"turnOff"}]} → Alexa.DeviceControls.Volume {"deviceSerialNumber":"Bedroom CRU","value":5}) → Alexa.TextCommand {"deviceSerialNumber":"Bedroom CRU","text":"tell sleep jar to start pink noise"} → Alexa.System.Wait {"waitTimeInSeconds":7200} → Alexa.DeviceControls.Stop {"devices":[{"deviceSerialNumber":"Bedroom CRU"}],"isAssociatedDevice":false} → ParallelNode (Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"includeList":["Spot Light 1","Spot Light 2","Spot Light 3","Spot Light 4"]}})) | Goodnight, prior core and bedtime playback pass, speech deferred |
| verify connection | Yes | CustomUtterance {"utterance":"verify connection","utterances":["verify connection","are you connected"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Sound {"deviceSerialNumber":"ALEXA_CURRENT_DSN","soundStringId":"boing_01"} → AlexaAnnouncement {"expireAfter":"PT5S","content":[{"display":{"title":"Alexa Routines","body":"connected!"},"speak":{"type":"text","value":"connected!"}}],"target":{}} → Alexa.Notifications.SendMobilePush {"notificationMessage":"connected!","title":"Amazon Alexa"} → Alexa.FunFact.Play {"deviceSerialNumber":"ALEXA_CURRENT_DSN"}) | Network Check written result, spoken and phone delivery open |
| turn on the TV | No | CustomUtterance {"utterance":"turn on the tv","utterances":["turn on the tv","watch tv","turn on tv"]} | SerialNode (Alexa.Sound {"deviceSerialNumber":"Kitchen 5TG","soundStringId":"med_ui_success_generic_1-1"} → Alexa.Speak {"deviceSerialNumber":"Kitchen 5TG","textToSpeak":"now turn on the apple tv"} → ParallelNode (Alexa.SmartHome.Batch {"target":"Christmas Tree","operations":[{"type":"turnOn"}]})) | Disabled reference |
| Christmas Tree: Turned On | Yes | Alexa.Trigger.ConnectedDevice.Alexa.PowerController#3#powerState {"value":"ON","target":"Christmas Tree"} | SerialNode (Alexa.SmartHome.Batch {"target":"d82d878f-3a17-4a39-b022-5901b90241fe","operations":[{"type":"turnOn"},{"instance":"1","mode":"6","type":"setModeValue"},{"brightness":30,"type":"setBrightness"}]}) | HA tree accent sync, prior color/effect readback |
| guard home actions | Yes | Alexa.Trigger.HomeModes.ModeStateChange {"state":"HOME"} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"Kitchen 5TG","value":50} → Alexa.Sound {"soundStringId":"med_ui_success_generic_1-1","deviceSerialNumber":"Kitchen 5TG"} → Alexa.Speak {"deviceSerialNumber":"Kitchen 5TG","textToSpeak":"disabling away mode settings"} → ParallelNode (Alexa.SmartHome.Batch {"target":"wyzecam_app_notifs","operations":[{"type":"turnOff"}]} → Alexa.System.Wait {"waitTimeInSeconds":10}) → Alexa.TextCommand {"text":"ask ecobee to resume the schedule","deviceSerialNumber":"Kitchen 5TG"} → Alexa.System.Wait {"waitTimeInSeconds":10} → Alexa.TextCommand {"text":"disable away goodnight routine","deviceSerialNumber":"Kitchen 5TG"} → Alexa.System.Wait {"waitTimeInSeconds":10} → Alexa.Speak {"deviceSerialNumber":"Kitchen 5TG","textToSpeak":"done disabling away mode settings"}) | Arrive Home, manual by choice, prior direct pass |
| Hydra: Turned On | No | Alexa.Trigger.ConnectedDevice.Alexa.PowerController#3#powerState {"value":"ON","target":"Hydra"} | SerialNode (ParallelNode (Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOn"}],"filter":{"includeList":["China Cabinet","Living Room Table Lamp"]}} → Alexa.System.Wait {"waitTimeInSeconds":300}) → ParallelNode (Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"includeList":["China Cabinet","Hydra","Living Room Table Lamp"]}})) | Disabled reference |
| Startseite | Yes | Alexa.Trigger.HomeModes.ModeRoutineStateChange {"state":"HOME"} | DoNothing {"doNothing":[]} | No useful action, candidate for retirement |
| stop by the way | No | AbsoluteTimeSchedule {"schedule":{"@type":"RRULE","triggerTime":"120000","triggerTimes":null,"timeZoneId":"America/New_York","recurrence":"RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=SU,MO,TU,WE,TH,FR,SA"},"customer":{"@type":"ac:Person"}} | Alexa.TextCommand {"deviceSerialNumber":"Kitchen 5TG","text":"stop by the way"} | Disabled reference |
| x living room night lights | Yes | CustomUtterance {"utterance":"living room night lights","utterances":["living room night lights"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, living room night lights."}) | Living Room Night Lights, prior direct pass, conversion pending |
| cat boxes | No | CustomUtterance {"utterance":"cat boxes","utterances":["cat boxes","i did the cat boxes"]} | Alexa.TextCommand {"deviceSerialNumber":"ALEXA_CURRENT_DSN","text":"tell Our Groceries check off \"cat boxes\" from \".my todo list\""} | Disabled reference |
| x office lights | Yes | CustomUtterance {"utterance":"office lights","utterances":["office lights"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, office lights."}) | Office Lights, prior exactly-once device pass |
| good morning | Yes | CustomUtterance {"utterance":"good morning"} | SerialNode (Alexa.Sound {"deviceSerialNumber":"ALEXA_CURRENT_DSN","soundStringId":"med_ui_success_generic_1-1"} → Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":26} → Alexa.Time.Play {"deviceSerialNumber":"ALEXA_CURRENT_DSN"} → Alexa.Date.Play {"deviceSerialNumber":"ALEXA_CURRENT_DSN"} → Alexa.GoodMorning.Play {"deviceSerialNumber":"ALEXA_CURRENT_DSN"} → Alexa.Weather.Play {"deviceSerialNumber":"ALEXA_CURRENT_DSN"} → Alexa.Operation.SkillConnections.amzn1.ask.skill.abaaaa90-2396-4255-a9bd-75bcb5998de3.AirQuality {"targetDevice":{"deviceSerialNumber":"ALEXA_CURRENT_DSN"},"connectionRequest":{"uri":"connection://amzn1.ask.skill.abaaaa90-2396-4255-a9bd-75bcb5998de3.AirQuality/1?provider=amzn1.ask.skill.abaaaa90-2396-4255-a9bd-75bcb5998de3","input":{}}} → Alexa.Joke.Play {"deviceSerialNumber":"ALEXA_CURRENT_DSN"} → ParallelNode (Alexa.SmartHome.Batch {"target":"Dresser Light","operations":[{"brightness":30,"duration":30,"type":"rampBrightness"}]} → Alexa.SmartHome.Batch {"target":"Andrew Light","operations":[{"type":"turnOn"},{"brightness":30,"duration":30,"type":"rampBrightness"}]} → Alexa.SmartHome.Batch {"target":"Bedroom Headboard Light","operations":[{"type":"turnOn"}]} → Alexa.SmartHome.Batch {"target":"Kitchen Counter Lights","operations":[{"type":"turnOn"},{"brightness":10,"type":"setBrightness"}]} → Alexa.Calendar.PlayToday {"deviceSerialNumber":"ALEXA_CURRENT_DSN"}) → Alexa.TextCommand {"deviceSerialNumber":"ALEXA_CURRENT_DSN","text":"tell “our groceries“ what is on “.my to do list“"} → Alexa.System.Wait {"waitTimeInSeconds":5} → Alexa.TextCommand {"deviceSerialNumber":"ALEXA_CURRENT_DSN","text":"where's my stuff"} → Alexa.System.Wait {"waitTimeInSeconds":5} → Alexa.Sound {"deviceSerialNumber":"ALEXA_CURRENT_DSN","soundStringId":"med_ui_success_generic_1-1"}) | Good Morning, prior direct and Office voice pass, briefing deferred |
| x gym lights | Yes | CustomUtterance {"utterance":"gym lights","utterances":["gym lights"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, gym lights."}) | Gym Lights, prior direct pass |
| guard away actions | Yes | Alexa.Trigger.HomeModes.ModeStateChange {"state":"AWAY"} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"Kitchen 5TG","value":50} → Alexa.Sound {"soundStringId":"med_ui_success_generic_1-1","deviceSerialNumber":"Kitchen 5TG"} → Alexa.Speak {"deviceSerialNumber":"Kitchen 5TG","textToSpeak":"Enabling away mode settings"} → ParallelNode (Alexa.SmartHome.Batch {"target":"wyzecam_app_notifs","operations":[{"type":"turnOn"}]} → Alexa.System.Wait {"waitTimeInSeconds":10}) → Alexa.TextCommand {"text":"tell ecobee I'm away","deviceSerialNumber":"Kitchen 5TG"} → Alexa.System.Wait {"waitTimeInSeconds":10} → Alexa.TextCommand {"text":"enable away goodnight routine","deviceSerialNumber":"Kitchen 5TG"} → Alexa.System.Wait {"waitTimeInSeconds":10} → Alexa.Speak {"deviceSerialNumber":"Kitchen 5TG","textToSpeak":"done enabling away mode settings"}) | Leave Home, manual by choice, prior direct pass, away-goodnight choice open |
| warm up the car | Yes | CustomUtterance {"utterance":"warm up the car","utterances":["warm up the car"]} | SerialNode (Alexa.Sound {"deviceSerialNumber":"ALEXA_CURRENT_DSN","soundStringId":"amzn_sfx_scifi_engines_on_02"} → Alexa.TextCommand {"deviceSerialNumber":"ALEXA_CURRENT_DSN","text":"tell kia to set climate control to 72 degrees"}) | Warm Car saved, switch physically tested, scene and voice pending |
| light the menorah | No | Alexa.Trigger.Event.Sunset {"recurrencePattern":"RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=SU,MO,TU,WE,TH,FR,SA","timeZoneId":"America/Los_Angeles","latitude":47.7,"timeOffset":0,"addressId":"M3HFHOCGCEIEL6VPD22UG12EID3ISELEDA3HDELESI3DIEXPXTQ2EYA2OXKWKI5S","longitude":-117.5} | SerialNode (AlexaAnnouncement {"expireAfter":"PT5S","content":[{"display":{"title":"Alexa Routines","body":"Put on your yarmulke, It's time for Chanukah"},"speak":{"type":"text","value":"Put on your yarmulke, It's time for Chanukah"}}],"target":{}} → Alexa.Notifications.SendMobilePush {"notificationMessage":"Put on your yarmulke, It's time for Chanukah","title":"Amazon Alexa"}) | Disabled reference |
| morning volume bedroom | Yes | AbsoluteTimeSchedule {"schedule":{"@type":"RRULE","triggerTime":"031500","triggerTimes":null,"timeZoneId":"America/Los_Angeles","recurrence":"RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=SU,MO,TU,WE,TH,FR,SA"},"customer":{"@type":"ac:Person"}} | Alexa.DeviceControls.Volume {"value":"30","deviceSerialNumber":"G0911B0594740VE8"} | HA Morning Speaker Volume, prior idle and playing tests |
| Abwesend | Yes | Alexa.Trigger.HomeModes.ModeRoutineStateChange {"state":"AWAY"} | Alexa.SmartHome.AwayLighting.simulateOccupancy {"simulateOccupancyState":"on"} | Occupancy simulation decision pending |
| start work | Yes | CustomUtterance {"utterance":"start work","utterances":["start work"]} | SerialNode (Alexa.Sound {"deviceSerialNumber":"ALEXA_CURRENT_DSN","soundStringId":"squeaky_12"} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"work, work, work. work, work, work. work, work, work."} → Alexa.System.Wait {"waitTimeInSeconds":5} → ParallelNode (Alexa.SmartHome.Batch {"target":"Office Andrew Desk","operations":[{"type":"turnOn"},{"brightness":80,"type":"setBrightness"},{"colorTemperatureName":"daylight_white","type":"setColorTemperature"}]} → Alexa.SmartHome.Batch {"target":"Office Jen Desk","operations":[{"type":"turnOn"},{"brightness":80,"type":"setBrightness"},{"colorTemperatureName":"daylight_white","type":"setColorTemperature"}]} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"The greatest joy, is the joy of duty."}) → Alexa.TextCommand {"deviceSerialNumber":"ALEXA_CURRENT_DSN","text":"play \"SiriusXM 1st Wave\" on Office"} → Alexa.System.Wait {"waitTimeInSeconds":5} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"there are monkeyboys in the facility"} → Alexa.System.Wait {"waitTimeInSeconds":5} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Why is there a watermelon there?"} → AlexaAnnouncement {"expireAfter":"PT5S","content":[{"display":{"title":"Alexa Routines","body":"don't forget to git pull!"},"speak":{"type":"text","value":"don't forget to git pull!"}}],"target":{"devices":[{"deviceSerialNumber":"Office 5A1","deviceTypeId":"A7WXQPH584YP"}]}}) | Start Work, prior core path pass, SiriusXM deferred |
| groundhog day | Yes | doorbellEventSourceTrigger {"value":"PRESSED","target":"IFTTTrigger-3"} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"Bedroom CRU","value":10} → Alexa.Music.PlaySearchPhrase {"deviceSerialNumber":"Bedroom CRU","musicProviderId":"AMAZON_MUSIC","searchPhrase":"I Got You Babe"}) | Media-only follow-up, alternate playback unavailable |
| x bedside lights | Yes | CustomUtterance {"utterance":"bedside lights","utterances":["bedside lights"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, bedside lights."}) | Bedside Lights, prior direct pass, conversion pending |
| help | No | CustomUtterance {"utterance":"i need help","utterances":["i need help"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"G0911B0594740VE8","value":100} → ParallelNode (Alexa.SmartHome.Batch {"target":"Jen Light","operations":[{"type":"turnOn"},{"brightness":10,"type":"setBrightness"}]} → Alexa.SmartHome.Batch {"target":"Dresser Light","operations":[{"type":"turnOn"},{"brightness":10,"type":"setBrightness"}]} → AlexaAnnouncement {"expireAfter":"PT5S","content":[{"display":{"title":"Alexa Routines","body":"Andrew, wake up! Jen needs help."},"speak":{"type":"text","value":"Andrew, wake up! Jen needs help."}}],"target":{"devices":[{"deviceSerialNumber":"G0911B0594740VE8","deviceTypeId":"A4ZP7ZC4PI6TO"}]}}) → Alexa.System.Wait {"waitTimeInSeconds":30} → Alexa.DeviceControls.Volume {"deviceSerialNumber":"G0911B0594740VE8","value":20}) | Disabled reference |
| morning volume kitchen | Yes | AbsoluteTimeSchedule {"schedule":{"@type":"RRULE","triggerTime":"031500","triggerTimes":null,"timeZoneId":"America/Los_Angeles","recurrence":"RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=SU,MO,TU,WE,TH,FR,SA"},"customer":{"@type":"ac:Person"}} | Alexa.DeviceControls.Volume {"deviceSerialNumber":"Kitchen 5TG","value":30} | HA Morning Speaker Volume, prior idle test |
| goodnight | No | CustomUtterance {"utterance":"goodnight","utterances":["goodnight"]} | SerialNode (Alexa.DeviceControls.Stop {"devices":[{"deviceSerialNumber":"ALEXA_ALL_DSN"}],"isAssociatedDevice":false} → Alexa.Sound {"deviceSerialNumber":"Bedroom CRU","soundStringId":"med_ui_success_generic_1-1"} → AlexaAnnouncement {"expireAfter":"PT5S","content":[{"display":{"title":"Alexa Routines","body":"goodnight, ding ding ding ding"},"speak":{"type":"text","value":"goodnight, ding ding ding ding"}}],"target":{"devices":[{"deviceSerialNumber":"Bedroom CRU","deviceTypeId":"A2U21SRK4QGSE1"}]}} → ParallelNode (Alexa.SmartHome.Batch {"target":"Gym","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"groupId":"Living Room"}} → Alexa.SmartHome.Batch {"target":"Front Porch","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Carport","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Front Yard","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Office","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"groupId":"Kitchen"}} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"includeList":["d82d878f-3a17-4a39-b022-5901b90241fe","Closet Fan Light 1","Closet Fan Light 2"]}} → Alexa.SmartHome.Batch {"target":"Kitchen Counter Lights","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Guest Room","operations":[{"type":"turnOff"}]} → Alexa.Speak {"deviceSerialNumber":"Bedroom CRU","textToSpeak":"Andrew, did you lock the doors?"}) → Alexa.Speak {"deviceSerialNumber":"Bedroom CRU","textToSpeak":"Jen, did you turn off the downstairs lights?"} → Alexa.Speak {"deviceSerialNumber":"Bedroom CRU","textToSpeak":"Andrew, did you put on your sleep tracker?"} → Alexa.GoodNight.Play {"deviceSerialNumber":"Bedroom CRU"} → ParallelNode (Alexa.SmartHome.Batch {"target":"Bedroom","operations":[{"type":"turnOff"}]} → Alexa.DeviceControls.Volume {"deviceSerialNumber":"Bedroom CRU","value":5}) → Alexa.TextCommand {"deviceSerialNumber":"Bedroom CRU","text":"tell sleep jar to start pink noise"} → Alexa.System.Wait {"waitTimeInSeconds":7200} → Alexa.DeviceControls.Stop {"devices":[{"deviceSerialNumber":"Bedroom CRU"}],"isAssociatedDevice":false} → ParallelNode (Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"includeList":["Spot Light 1","Spot Light 2","Spot Light 3","Spot Light 4"]}})) | Disabled reference |
| x closet lights | Yes | CustomUtterance {"utterance":"closet","utterances":["closet","closet lights"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, closet lights."}) | Closet, prior direct and owner voice pass |
| x TV lights | Yes | CustomUtterance {"utterance":"TV lights"} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, TV lights."}) | TV Lights, prior direct pass, conversion pending |
| disable light the menorah routine | Yes | doorbellEventSourceTrigger {"value":"PRESSED","target":"IFTTTrigger-2"} | Alexa.TextCommand {"deviceSerialNumber":"Office 5A1","text":"disable light the menorah routine"} | HA calendar handles end boundary, verify delivery decision |
| get ready for bed | Yes | CustomUtterance {"utterance":"get ready for bed","utterances":["get ready for bed"]} | SerialNode (Alexa.DeviceControls.Stop {"devices":[{"deviceSerialNumber":"ALEXA_ALL_DSN"}],"isAssociatedDevice":false} → AlexaAnnouncement {"expireAfter":"PT5S","content":[{"display":{"title":"Alexa Routines","body":"let's get ready for bed"},"speak":{"type":"text","value":"let's get ready for bed"}}],"target":{}} → Alexa.Calendar.PlayTomorrow {"deviceSerialNumber":"ALEXA_CURRENT_DSN"} → Alexa.Weather.Play {"deviceSerialNumber":"ALEXA_CURRENT_DSN"} → ParallelNode (Alexa.SmartHome.Batch {"target":"Front Porch","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Office","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Gym","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"d82d878f-3a17-4a39-b022-5901b90241fe","operations":[{"type":"turnOn"},{"instance":"1","mode":"4","type":"setModeValue"},{"brightness":15,"type":"setBrightness"}]} → Alexa.SmartHome.Batch {"target":"Dresser Light","operations":[{"type":"turnOn"},{"brightness":20,"type":"setBrightness"}]} → Alexa.SmartHome.Batch {"target":"Andrew Light","operations":[{"type":"turnOn"},{"brightness":15,"type":"setBrightness"}]} → Alexa.SmartHome.Batch {"target":"Jen Light","operations":[{"type":"turnOn"},{"brightness":15,"type":"setBrightness"}]} → Alexa.SmartHome.Batch {"target":"China Cabinet","operations":[{"type":"turnOn"}]} → Alexa.SmartHome.Batch {"target":"Living Room Table Lamp","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Stereo Cabinet Lamp","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"Closet Fan Light","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"includeList":["Dining Room Fan Light 1","Dining Room Fan Light 2"]}} → Alexa.SmartHome.Batch {"target":"Kitchen Counter Lights","operations":[{"type":"turnOff"}]} → Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOn"},{"brightness":5,"type":"setBrightness"}],"filter":{"includeList":["Kitchen Sink Light","Kitchen Table Light"]}} → Alexa.TextCommand {"deviceSerialNumber":"ALEXA_CURRENT_DSN","text":"play \"Spa Radio\" from Pandora on Bedroom"}) → Alexa.Sound {"deviceSerialNumber":"ALEXA_CURRENT_DSN","soundStringId":"med_ui_success_generic_1-1"} → ParallelNode (Alexa.SmartHome.Batch {"target":"LIGHT selection","operations":[{"type":"turnOff"}],"filter":{"includeList":["Carport Plug 2","Carport Plug 1","Front Porch Plug 1","Front Porch Plug 2","Side Yard Plug 1","Side Yard Plug 2"]}})) | Bed Prep, prior media/core pass, briefing deferred |
| enable light the menorah routine | Yes | doorbellEventSourceTrigger {"value":"PRESSED","target":"IFTTTrigger-1"} | Alexa.TextCommand {"deviceSerialNumber":"Office 5A1","text":"enable light the menorah routine"} | HA calendar handles start boundary, verify delivery decision |
| x feed the cats | Yes | CustomUtterance {"utterance":"feed the cats","utterances":["feed the cats","alimentar a los gatos","feed your cats"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, feed the cats."}) | Feed Cats prior direct feeding pass, normal-feeding voice retry pending |
| turn off the TV | No | CustomUtterance {"utterance":"turn off the TV","utterances":["turn off the TV","turn off tv"]} | SerialNode (Alexa.SmartHome.Batch {"target":"Christmas Tree","operations":[{"type":"turnOff"}]}) | Disabled reference |
| cat box reminder | No | Alexa.Trigger.Event.Sunrise {"recurrencePattern":"RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=SU,MO,TU,WE,TH,FR,SA","timeZoneId":"America/Los_Angeles","latitude":47.7,"timeOffset":0,"addressId":"M3HFHOCGCEIEL6VPD22UG12EID3ISELEDA3HDELESI3DIEXPXTQ2EYA2OXKWKI5S","longitude":-117.5} | Alexa.TextCommand {"deviceSerialNumber":"Laundry Room 605","text":"tell Our Groceries to add Cat Boxes to \"My To Do List\""} | Disabled reference |
| x guest room lights | Yes | CustomUtterance {"utterance":"guest room lights","utterances":["guest room lights"]} | SerialNode (Alexa.DeviceControls.Volume {"deviceSerialNumber":"ALEXA_CURRENT_DSN","value":50} → Alexa.Speak {"deviceSerialNumber":"ALEXA_CURRENT_DSN","textToSpeak":"Siri, guest room lights."}) | Guest Room Lights, prior direct pass |

## Apple Home saved actions and bridge dependencies

All 29 sets resolved. The four hidden sets are linked to the four live native automations. These actions form a minimum exposure dependency list. HomeView, personal automations and manual-use checks are pending.

| Set | Saved actions |
| --- | --- |
| Guest Room Lights | House Controls / Guest Room Lights Toggle (57207624-D3CD-5DCD-A9A1-6613BBADCC6C) power=1 |
| Home Fan | Basement / My e3lite (8BEF6FC0-5169-598D-BBBB-25A038A19666) active=1; Basement / My e3lite (8BEF6FC0-5169-598D-BBBB-25A038A19666) target_fan_state=1 |
| Office Lights | House Controls / Office Desk Lights Toggle (8F568A00-8265-555B-BFCA-806CE3EA746F) power=1 |
| Metric Office | None |
| Spa | None |
| Dining Room Lights | House Controls / Dining Room Lights Toggle (8B1041A6-5514-53B4-B57B-FA2EAD5F9039) power=1 |
| Christmas Tree | House Controls / Toggle Christmas Lights (B0221620-5801-5503-A8BC-62FE8284A5EC) power=1 |
| Living Room Night Lights | Living Room / Living Room Table Lamp (3CABE4E0-2712-55A3-964C-888DB50426F3) power=1; Living Room / Living Room Table Lamp (3CABE4E0-2712-55A3-964C-888DB50426F3) brightness=20; Living Room / Living Room Table Lamp (3CABE4E0-2712-55A3-964C-888DB50426F3) color_temperature=454; Living Room / Stereo Cabinet Lamp (4FF3DCAE-F164-5526-B7E8-B14E4BDC1FB4) power=1; Living Room / Stereo Cabinet Lamp (4FF3DCAE-F164-5526-B7E8-B14E4BDC1FB4) brightness=20; Living Room / Hydra (7318B080-C387-5A9C-9DD0-F5E7517B3962) power=0; Dining Room / Dining Room Fan Light 1 (F78372C1-F912-54FB-B4D4-8884151B6978) power=0; Living Room / China Cabinet (69F1A351-4944-547A-A461-C36C30D8BB0B) power=1; Dining Room / Dining Room Fan Light 2 (3AC2BDD9-480F-5C2E-AFFD-679928957DC0) power=0 |
| Bedside Lights | Bedroom / Andrew Light (0AF5E1AB-C85D-50A9-AB84-590941056C33) brightness=15; Bedroom / Dresser Light (5636C7DE-841E-54D2-B930-664BD5B3F4CA) brightness=15; Bedroom / Bedroom Headboard Light (CEE54D6E-9463-5EBA-BE83-E5F86DD2A94D) power=1; Bedroom / Andrew Light (0AF5E1AB-C85D-50A9-AB84-590941056C33) power=1; Bedroom / Andrew Light (0AF5E1AB-C85D-50A9-AB84-590941056C33) color_temperature=370; Bedroom / Jen Light (E63ED6BC-9152-5DA9-9CC8-E397971E70FC) color_temperature=370; Bedroom / Dresser Light (5636C7DE-841E-54D2-B930-664BD5B3F4CA) power=1; Bedroom / Jen Light (E63ED6BC-9152-5DA9-9CC8-E397971E70FC) brightness=15; Bedroom / Jen Light (E63ED6BC-9152-5DA9-9CC8-E397971E70FC) power=1 |
| Kitchen Night Lights | Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) brightness=20; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) power=1; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) color_temperature=326; Kitchen / Kitchen Counter 2 (77E7B413-F996-509C-8A6B-78ACBFBF35A5) brightness=20; Kitchen / Kitchen Counter 3 (FF4BB539-0607-5B4A-A512-6A404274E09A) brightness=20; Kitchen / Kitchen Sink Light (437C0575-B70B-52BD-8991-039B73461CD8) power=1; Kitchen / Kitchen Counter 2 (77E7B413-F996-509C-8A6B-78ACBFBF35A5) power=1; Kitchen / Kitchen Counter 1 (31D19626-76D4-5F8C-B546-8173ED2BD654) brightness=20; Kitchen / Kitchen Sink Light (437C0575-B70B-52BD-8991-039B73461CD8) brightness=20; Kitchen / Kitchen Counter 3 (FF4BB539-0607-5B4A-A512-6A404274E09A) power=1; Kitchen / Kitchen Counter 1 (31D19626-76D4-5F8C-B546-8173ED2BD654) power=1; Kitchen / Kitchen Sink Light (437C0575-B70B-52BD-8991-039B73461CD8) color_temperature=370 |
| Cleaning Lights | House Controls / HA Invoke Cleaning Lights (0322B0F7-3069-5BC7-8A0D-40D958D5CEE1) power=1 |
| Closet | House Controls / Closet Fan Lights Toggle (667E32A7-F9F8-5C6A-81E8-909384828E82) power=1 |
| TV Lights | Living Room / Living Room Table Lamp (3CABE4E0-2712-55A3-964C-888DB50426F3) color_temperature=454; Kitchen / Kitchen Counter 3 (FF4BB539-0607-5B4A-A512-6A404274E09A) power=1; Kitchen / Kitchen Counter 2 (77E7B413-F996-509C-8A6B-78ACBFBF35A5) power=1; Living Room / Living Room Table Lamp (3CABE4E0-2712-55A3-964C-888DB50426F3) brightness=20; Kitchen / Kitchen Counter 1 (31D19626-76D4-5F8C-B546-8173ED2BD654) brightness=20; Living Room / Hydra (7318B080-C387-5A9C-9DD0-F5E7517B3962) power=0; Kitchen / Kitchen Counter 3 (FF4BB539-0607-5B4A-A512-6A404274E09A) brightness=20; Dining Room / Dining Room Fan Light 1 (F78372C1-F912-54FB-B4D4-8884151B6978) power=0; Living Room / Living Room Table Lamp (3CABE4E0-2712-55A3-964C-888DB50426F3) power=1; Kitchen / Kitchen Sink Light (437C0575-B70B-52BD-8991-039B73461CD8) color_temperature=370; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) color_temperature=326; Kitchen / Kitchen Counter 2 (77E7B413-F996-509C-8A6B-78ACBFBF35A5) brightness=20; Kitchen / Kitchen Sink Light (437C0575-B70B-52BD-8991-039B73461CD8) power=1; Kitchen / Kitchen Sink Light (437C0575-B70B-52BD-8991-039B73461CD8) brightness=20; Living Room / China Cabinet (69F1A351-4944-547A-A461-C36C30D8BB0B) power=0; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) brightness=20; Dining Room / Dining Room Fan Light 2 (3AC2BDD9-480F-5C2E-AFFD-679928957DC0) power=0; Living Room / Stereo Cabinet Lamp (4FF3DCAE-F164-5526-B7E8-B14E4BDC1FB4) brightness=20; Living Room / Stereo Cabinet Lamp (4FF3DCAE-F164-5526-B7E8-B14E4BDC1FB4) power=1; Kitchen / Kitchen Counter 1 (31D19626-76D4-5F8C-B546-8173ED2BD654) power=1; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) power=1 |
| Gym Lights | House Controls / Gym Lights Toggle (C4490282-8360-5AE0-B698-03B885E18F2F) power=1 |
| Start Work | House Controls / Start Work (D6F7D549-4348-50A3-B455-AF98557ED726) power=1 |
| Bed Prep | House Controls / HA Invoke Bed Prep (E4BDD616-4C88-5B14-9ED6-BA1EB6131A4F) power=1 |
| Goodnight | House Controls / HA Invoke Goodnight (B4FC740A-13AF-50A4-8CDD-0954D0665AEB) power=1 |
| Cleaning Done | House Controls / HA Invoke Cleaning Done (E872CCDC-8461-59DC-A18B-71A04E8FFD02) power=1 |
| Feed Cats | House Controls / Trigger Cat Feeders (0D06E9E6-93ED-5E0C-A68D-482C99B738C2) power=1 |
| Warm Car | House Controls / HA Invoke Vehicle Climate (BF13D617-C752-5A47-90B6-39C6F1FE754C) power=1 |
| Network Check | House Controls / HA Invoke Connection Check (C00B11CC-95E5-54B8-A726-03BB0CFD54B6) power=1 |
| Arrive Home | House Controls / HA Invoke Arrival Mode (6B5E7715-7FCD-5931-A702-C73A9675DD77) power=1 |
| Good Night | None |
| Leave Home | House Controls / HA Invoke Departure Mode (C4121801-BF7A-5943-AEB4-FDF4AF7F268F) power=1 |
| Good Morning | House Controls / HA Invoke Good Morning (497E4172-8178-5371-962E-E77B307F768B) power=1 |
| Front Lights at Dusk (hidden) | Front Porch / Front Porch Light 2 (A6311E24-79D8-54E4-A4ED-559CDAD983E3) brightness=50; Carport / Carport Lights (C0DED9B5-D088-5AE9-B0BD-8D5255074258) power=1; Side Yard / Side Yard Lights (AA521AA1-9F04-53FB-8D11-09CF33C3EA61) power=1; Front Yard / Outdoor Plug 7C78B2612FA4 Carport Plug 1 (7EF3DA85-DE4B-57DE-A5AA-EAC7F198452A) power=1; Front Porch / Front Porch Light 1 (3EA93266-6540-556E-9E84-B6ED6C8C42A2) brightness=50; Front Porch / Front Porch Light 1 (3EA93266-6540-556E-9E84-B6ED6C8C42A2) saturation=66.66666865348816; Front Porch / Front Porch Light 1 (3EA93266-6540-556E-9E84-B6ED6C8C42A2) power=1; Front Porch / Front Porch Light 2 (A6311E24-79D8-54E4-A4ED-559CDAD983E3) saturation=66.66666865348816; Front Yard / Outdoor Plug 7C78B26150DF Side Yard Plug 1 (4C0F6EB7-5C53-581E-80B2-10CFB7764377) power=1; Front Porch / Front Porch Light 2 (A6311E24-79D8-54E4-A4ED-559CDAD983E3) hue=29.64706153729374; Front Porch / Front Porch Light 2 (A6311E24-79D8-54E4-A4ED-559CDAD983E3) power=1; Front Porch / Front Porch Light 1 (3EA93266-6540-556E-9E84-B6ED6C8C42A2) hue=29.64706153729374 |
| Front Porch Lights at Sunrise (hidden) | Front Porch / Front Porch Light 1 (3EA93266-6540-556E-9E84-B6ED6C8C42A2) saturation=67; Front Porch / Front Porch Light 1 (3EA93266-6540-556E-9E84-B6ED6C8C42A2) hue=30; Front Porch / Front Porch Light 2 (A6311E24-79D8-54E4-A4ED-559CDAD983E3) saturation=67; Front Porch / Front Porch Light 1 (3EA93266-6540-556E-9E84-B6ED6C8C42A2) power=1; Front Porch / Front Porch Light 1 (3EA93266-6540-556E-9E84-B6ED6C8C42A2) brightness=50; Front Porch / Front Porch Light 2 (A6311E24-79D8-54E4-A4ED-559CDAD983E3) brightness=50; Front Porch / Front Porch Light 2 (A6311E24-79D8-54E4-A4ED-559CDAD983E3) power=1; Front Porch / Front Porch Light 2 (A6311E24-79D8-54E4-A4ED-559CDAD983E3) hue=30 |
| Evening Inside Lights (hidden) | Bedroom / Jen Light (E63ED6BC-9152-5DA9-9CC8-E397971E70FC) color_temperature=370; Bedroom / Andrew Light (0AF5E1AB-C85D-50A9-AB84-590941056C33) power=1; Kitchen / Kitchen Counter 3 (FF4BB539-0607-5B4A-A512-6A404274E09A) brightness=50; Bedroom / Bedroom Headboard Light (CEE54D6E-9463-5EBA-BE83-E5F86DD2A94D) power=1; Bedroom / Jen Light (E63ED6BC-9152-5DA9-9CC8-E397971E70FC) brightness=15; Bedroom / Dresser Light (5636C7DE-841E-54D2-B930-664BD5B3F4CA) power=1; Living Room / Living Room Table Lamp (3CABE4E0-2712-55A3-964C-888DB50426F3) color_temperature=454; Kitchen / Kitchen Counter 3 (FF4BB539-0607-5B4A-A512-6A404274E09A) power=1; Kitchen / Kitchen Counter 2 (77E7B413-F996-509C-8A6B-78ACBFBF35A5) brightness=50; Living Room / China Cabinet (69F1A351-4944-547A-A461-C36C30D8BB0B) power=1; Bedroom / Andrew Light (0AF5E1AB-C85D-50A9-AB84-590941056C33) brightness=15; Kitchen / Kitchen Sink Light (437C0575-B70B-52BD-8991-039B73461CD8) brightness=50; Kitchen / Kitchen Counter 1 (31D19626-76D4-5F8C-B546-8173ED2BD654) power=1; Living Room / Living Room Table Lamp (3CABE4E0-2712-55A3-964C-888DB50426F3) power=1; Kitchen / Kitchen Sink Light (437C0575-B70B-52BD-8991-039B73461CD8) power=1; Kitchen / Kitchen Counter 2 (77E7B413-F996-509C-8A6B-78ACBFBF35A5) power=1; Living Room / Living Room Table Lamp (3CABE4E0-2712-55A3-964C-888DB50426F3) brightness=50; Bedroom / Dresser Light (5636C7DE-841E-54D2-B930-664BD5B3F4CA) brightness=15; Bedroom / Andrew Light (0AF5E1AB-C85D-50A9-AB84-590941056C33) color_temperature=370; Kitchen / Kitchen Counter 1 (31D19626-76D4-5F8C-B546-8173ED2BD654) brightness=50; Bedroom / Jen Light (E63ED6BC-9152-5DA9-9CC8-E397971E70FC) power=1; Living Room / Stereo Cabinet Lamp (4FF3DCAE-F164-5526-B7E8-B14E4BDC1FB4) power=1; Kitchen / Kitchen Sink Light (437C0575-B70B-52BD-8991-039B73461CD8) color_temperature=370; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) power=1; Living Room / Stereo Cabinet Lamp (4FF3DCAE-F164-5526-B7E8-B14E4BDC1FB4) brightness=50; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) brightness=50; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) color_temperature=326 |
| Kitchen Table Light on at Sunset (hidden) | Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) power=1; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) color_temperature=326; Kitchen / Kitchen Table Light (0C58B077-5F40-5361-A28D-433C28772138) brightness=51 |

HA runtime returned all 947 active state records across five pages. The emergency outlet itself and its cloud connection each read On through the HA connector. This confirms a read path independent of Alexa. Media-server-down access and owner operation from the intended recovery client remain untested.

## Device and registration reconciliation

An exact display-name match is a candidate. Confirm device identity and operation before treating a candidate as covered. The HA registry table includes disabled device-backed entities in its counts. The Home table covers room-associated accessories returned by HomeClaw.

| Alexa smart-home name | Vendor/source | Reachability | HA exact-name candidate |
| --- | --- | --- | --- |
| Close Andrew's Garage | LiveKey / SKILL | REACHABLE | Unresolved |
| Laundry Room Sensor | Resideo / SKILL | REACHABLE | Unresolved |
| Deck Plug 1 | TP-LINK / SKILL | REACHABLE | Unresolved |
| Gym Fans | Wyze / SKILL | REACHABLE | switch.gym_gym_fans (off) |
| Carport Plug 2 | Wyze / SKILL | REACHABLE | Unresolved |
| HP ENVY 6400 series | HP / AAA | REACHABLE | sensor.office_hp_envy_6400_series (idle) |
| Front Porch Light 2 | IKEA of Sweden / SKILL | REACHABLE | light.front_porch_front_porch_light_2 (on) |
| Dresser Light | IKEA of Sweden / SKILL | REACHABLE | light.bedroom_dresser_light (on) |
| Kitchen Counter Light 3 | TP-LINK / SKILL | REACHABLE | light.kitchen_kitchen_counter_light_3 (on) |
| Water Heater Sensor | Resideo / SKILL | REACHABLE | Unresolved |
| Basement AUS | Amazon / AAA | REACHABLE | media_player.basement_basement_aus (idle) |
| 3317 Kitchen Cam | Wyze / SKILL | REACHABLE | camera.kitchen_3317_kitchen_cam (streaming) |
| TILSIT -- LEAVE ON! | TP-LINK / SKILL | REACHABLE | switch.office_tilsit_leave_on (on) |
| warm | atomi / SKILL | REACHABLE | Unresolved |
| Closet 59B | Amazon / AAA | REACHABLE | media_player.closet_closet_59b (idle) |
| Spot Light 1 | atomi smart / SKILL | REACHABLE | Unresolved |
| Front Porch Plug 2 | TP-LINK / SKILL | REACHABLE | Unresolved |
| Bedroom CRU | Amazon / AAA | REACHABLE | media_player.bedroom_bedroom_cru (idle) |
| Dining Robovac | EufyHome / SKILL | REACHABLE | vacuum.dining_room_dining_robovac (docked) |
| Dining Robovac | EufyHome / SKILL | REACHABLE | vacuum.dining_room_dining_robovac (docked) |
| Close Jen's garage | LiveKey / SKILL | REACHABLE | Unresolved |
| Bedroom | ecobee / SKILL | REACHABLE | Unresolved |
| Cat Feeder Bravo | Tuya / SKILL | REACHABLE | Unresolved |
| Cat Feeder Alpha | Tuya / SKILL | REACHABLE | Unresolved |
| Side Yard Plug 2 | Wyze / SKILL | REACHABLE | Unresolved |
| IFTTTrigger-3 | mkZense Inc. / SKILL | REACHABLE | Unresolved |
| Lounge D21 | Amazon / AAA | REACHABLE | media_player.lounge_lounge_d21 (idle) |
| Switch 3 | Tuya / SKILL | REACHABLE | Unresolved |
| Hydra | TP-LINK / SKILL | REACHABLE | switch.living_room_hydra (off) |
| Office Jen Desk | IKEA of Sweden / SKILL | REACHABLE | light.office_office_jen_desk (on) |
| Bedroom Fan Light 1 | IKEA of Sweden / SKILL | REACHABLE | light.bedroom_bedroom_fan_light_1 (unavailable) |
| Andrew Light | IKEA of Sweden / SKILL | REACHABLE | light.bedroom_andrew_light (on) |
| Snug Ceiling Lights | TP-LINK / SKILL | REACHABLE | light.basement_snug_ceiling_lights (off) |
| Kitchen Counter Light 2 | TP-LINK / SKILL | REACHABLE | light.kitchen_kitchen_counter_light_2 (on) |
| Spot Light 2 | atomi smart / SKILL | REACHABLE | Unresolved |
| Christmas Tree | TP-LINK / SKILL | REACHABLE | automation.christmas_tree (on) |
| Laundry Room 605 | Amazon / AAA | REACHABLE | media_player.basement_laundry_room_605 (idle) |
| Living Room Table Lamp | IKEA of Sweden / SKILL | REACHABLE | light.living_room_living_room_table_lamp (on) |
| Office 5A1 | Amazon / AAA | REACHABLE | media_player.office_office_5a1 (paused) |
| Cat Feeders | Tuya / SKILL | REACHABLE | Unresolved |
| Guest Room Wall Lights | TP-LINK / SKILL | REACHABLE | light.basement_guest_room_wall_lights (off) |
| Open Andrew's garage | LiveKey / SKILL | REACHABLE | Unresolved |
| Spot Light 3 | atomi smart / SKILL | REACHABLE | Unresolved |
| Guest Room 1PF | Amazon / AAA | REACHABLE | media_player.guest_room_guest_room_1pf (idle) |
| Dining Room Fan Light 1 | IKEA of Sweden / SKILL | REACHABLE | light.dining_room_dining_room_fan_light_1 (off) |
| Bedroom Fan Light 2 | IKEA of Sweden / SKILL | REACHABLE | light.bedroom_bedroom_fan_light_2 (unavailable) |
| Carport Plug 1 | Wyze / SKILL | REACHABLE | Unresolved |
| Stereo Cabinet Lamp | IKEA of Sweden / SKILL | REACHABLE | light.living_room_stereo_cabinet_lamp (on) |
| Front Porch Light 1 | IKEA of Sweden / SKILL | REACHABLE | light.front_porch_front_porch_light_1 (on) |
| Jen Light | IKEA of Sweden / SKILL | REACHABLE | light.bedroom_jen_light (on) |
| Switch 2 | Tuya / SKILL | REACHABLE | Unresolved |
| Guest Room | ecobee / SKILL | REACHABLE | Unresolved |
| Kitchen 5TG | Amazon / AAA | REACHABLE | media_player.kitchen_kitchen_5tg (idle) |
| Front Door | IJPUK Solutions / SKILL | REACHABLE | Unresolved |
| Office | ecobee / SKILL | REACHABLE | Unresolved |
| Main Bath AXU | Amazon / AAA | REACHABLE | media_player.main_bath_main_bath_axu (idle) |
| Front Porch Plug 1 | TP-LINK / SKILL | REACHABLE | Unresolved |
| 3317 Doorbell Cam | Wyze / SKILL | REACHABLE | camera.front_porch_3317_doorbell_cam (streaming) |
| Closet | ecobee / SKILL | REACHABLE | Unresolved |
| Gym Light | TP-LINK / SKILL | REACHABLE | switch.basement_gym_light (off) |
| Deck Plug 2 | TP-LINK / SKILL | REACHABLE | Unresolved |
| HP LaserJet M207-M212 | HP / AAA | REACHABLE | sensor.office_hp_laserjet_m207_m212 (idle) |
| Laundry Robovac | EufyHome / SKILL | REACHABLE | vacuum.basement_laundry_robovac (docked) |
| Laundry Robovac | EufyHome / SKILL | REACHABLE | vacuum.basement_laundry_robovac (docked) |
| wyzecam_app_notifs | Virtual Smart Home / SKILL | REACHABLE | Unresolved |
| Outdoor Smart Plug | Tuya / SKILL | REACHABLE | Unresolved |
| Guest Room Craft Desk | Wyze / SKILL | REACHABLE | switch.guest_room_guest_room_craft_desk (off) |
| Office Andrew Desk | IKEA of Sweden / SKILL | REACHABLE | light.office_office_andrew_desk (unavailable) |
| Kitchen Table Light | IKEA of Sweden / SKILL | REACHABLE | light.kitchen_kitchen_table_light (on) |
| IFTTTrigger-1 | mkZense Inc. / SKILL | REACHABLE | Unresolved |
| Laundry Braava | iRobot / SKILL | REACHABLE | Unresolved |
| My e3lite | ecobee / SKILL | REACHABLE | notify.basement_my_e3lite (unknown), climate.basement_my_e3lite (heat), weather.basement_my_e3lite (cloudy) |
| DynaNode | Wyze / SKILL | REACHABLE | switch.office_dynanode (on) |
| Dining Room Fan Light 2 | IKEA of Sweden / SKILL | REACHABLE | light.dining_room_dining_room_fan_light_2 (off) |
| Booth Light | TP-LINK / SKILL | REACHABLE | light.office_booth_light (on) |
| Dining Roomba | iRobot / SKILL | REACHABLE | Unresolved |
| Closet Fan Light 1 | IKEA of Sweden / SKILL | REACHABLE | light.closet_closet_fan_light_1 (off) |
| Laundry Roomba | iRobot / SKILL | REACHABLE | Unresolved |
| Refrigerator | LG Electronics / SKILL | REACHABLE | Unresolved |
| Side Yard Plug 1 | Wyze / SKILL | REACHABLE | Unresolved |
| Switch 1 | Tuya / SKILL | REACHABLE | Unresolved |
| China Cabinet | TP-LINK / SKILL | REACHABLE | switch.living_room_china_cabinet (on) |
| 3317 Litter Box Cam | Wyze / SKILL | REACHABLE | camera.basement_3317_litter_box_cam (streaming) |
| 3317 Front Door Cam | Wyze / SKILL | REACHABLE | camera.living_room_3317_front_door_cam (idle) |
| Kitchen Sink Light | IKEA of Sweden / SKILL | REACHABLE | light.kitchen_kitchen_sink_light (on) |
| IFTTTrigger-2 | mkZense Inc. / SKILL | REACHABLE | Unresolved |
| Spot Light 4 | atomi smart / SKILL | REACHABLE | Unresolved |
| Kitchen Cabinet | Wyze / SKILL | REACHABLE | light.kitchen_kitchen_cabinet (unavailable) |
| Closet Fan Light 2 | IKEA of Sweden / SKILL | REACHABLE | light.closet_closet_fan_light_2 (off) |
| Booth Fan | Wyze / SKILL | REACHABLE | switch.office_booth_fan (unavailable) |
| Window Kitty | Wyze / SKILL | REACHABLE | camera.jennifer_s_house_window_kitty (unavailable) |
| Kitchen Counter Light 1 | TP-LINK / SKILL | REACHABLE | light.kitchen_kitchen_counter_light_1 (on) |
| Open Jen's garage | LiveKey / SKILL | REACHABLE | Unresolved |
| Bedroom Headboard Light | Wyze / SKILL | REACHABLE | switch.bedroom_bedroom_headboard_light (on) |

| Alexa registration | Family | Reported online |
| --- | --- | --- |
| Guest Room 1PF | ECHO | true |
| Laundry Room 605 | ECHO | true |
| Office 5A1 | ECHO | true |
| Closet 59B | ECHO | true |
| Main Bath AXU | ECHO | true |
| Basement | WHA | true |
| Basement AUS | ECHO | true |
| Gym Soundbar | UNKNOWN | true |
| All Speakers | WHA | true |
| Downstairs | WHA | true |
| Upstairs | WHA | true |
| Kitchen 5TG | ECHO | true |
| Main Floor | WHA | true |
| Bedroom CRU | ECHO | true |
| Lounge D21 | ECHO | true |
| This Device | VOX | true |

| Alexa group | Type | Members |
| --- | --- | --- |
| Side Yard | SPACE | Side Yard Plug 1, Side Yard Plug 2 |
| Guest Bath | SPACE | Basement AUS, Basement AUS |
| Front Porch | SPACE | Front Porch Plug 1, 3317 Litter Box Cam, 3317 Doorbell Cam, Front Porch Light 1, Front Porch Light 2, Front Porch Plug 2 |
| Laundry Room | SPACE | Laundry Room 605, Water Heater Sensor, Laundry Roomba, Laundry Room Sensor, Laundry Robovac, Laundry Braava, Laundry Room 605 |
| Kitchen Counter Lights | SPACE | Kitchen Counter Light 2, Kitchen Counter Light 1, Kitchen Counter Light 3 |
| Bedroom | SPACE | Bedroom CRU, Andrew Light, Bedroom Headboard Light, Jen Light, Bedroom CRU, Bedroom, Dresser Light |
| Living Room | SPACE | Hydra, Christmas Tree, China Cabinet, Living Room Table Lamp, Stereo Cabinet Lamp |
| Closet Fan Light | SPACE | Closet Fan Light 2, Closet Fan Light 1 |
| Hall | SPACE |  |
| Carport | SPACE | Carport Plug 2 |
| Lounge | SPACE | Lounge D21, Lounge D21, Snug Ceiling Lights |
| Guest Room | SPACE | Guest Room 1PF, Guest Room Wall Lights, Guest Room Craft Desk, Guest Room 1PF |
| Stairs | SPACE |  |
| Deck | SPACE | Deck Plug 1, Deck Plug 2 |
| Office | SPACE | Office 5A1, Booth Light, Office Jen Desk, Office 5A1, HP LaserJet M207-M212, Office Andrew Desk, HP ENVY 6400 series, 3317 Front Door Cam |
| Basement | SPACE | My e3lite |
| Closet | SPACE | Closet 59B, Closet Fan Light 2, Closet 59B, Closet Fan Light 1 |
| Outside | SPACE |  |
| Passthrough Closet | SPACE |  |
| Kitchen | SPACE | Kitchen 5TG, Kitchen Counter Light 2, Kitchen Counter Light 1, Refrigerator, Cat Feeder Alpha, 3317 Kitchen Cam, Kitchen Sink Light, Cat Feeders, Kitchen Counter Light 3, Kitchen Table Light, Kitchen 5TG, Cat Feeder Bravo, Kitchen Cabinet |
| Downstairs Hall | SPACE |  |
| Main Floor | SPACE |  |
| Storage Room | SPACE |  |
| Front Yard | SPACE | Carport Plug 1, Side Yard Plug 1 |
| Do not use | SPACE |  |
| Main Bath | SPACE | Main Bath AXU, Main Bath AXU |
| Gym | SPACE | Gym Soundbar, Gym Light, Gym Fans |
| Dining Room | SPACE | Dining Robovac, Dining Roomba, Dining Room Fan Light 1, Dining Room Fan Light 2 |

| HA registry device | Area | Integration | Entity count |
| --- | --- | --- | --- |
|  Christmas Tree Accent Light | living_room | lifx | 6 |
| [LG] webOS TV EF9500 | gym | music_assistant | 2 |
| [LG] webOS TV OLED55C2PUA | living_room | music_assistant | 2 |
| [LG] webOS TV OLED55C2PUA | gym | music_assistant | 1 |
| 🍉🎧Pro | office | icloud | 16 |
| 🍉16PM | bedroom | icloud | 24 |
| 3317 Doorbell Cam | front_porch | wyzeapi | 3 |
| 3317 Front Door Cam | living_room | wyzeapi | 5 |
| 3317 Kitchen Cam | kitchen | wyzeapi | 5 |
| 3317 Litter Box Cam | basement | wyzeapi | 5 |
| AirNow | office | airnow | 5 |
| All Speakers | Unassigned | alexa_devices | 3 |
| Andrew Light | bedroom | tradfri | 1 |
| <andrew.rich@gmail.com> | office | icloud | 8 |
| <andrew.rich@gmail.com> | Unassigned | alexa_devices | 30 |
| ARiCH-MAC | office | music_assistant | 2 |
| ASiAGO | office | icloud | 22 |
| ASiAGO | office | music_assistant | 2 |
| ATS_1090 | gym | music_assistant | 2 |
| Back Tree | back_yard | bhyve | 11 |
| Backup | Unassigned | backup | 6 |
| Basement | Unassigned | alexa_devices | 3 |
| Basement AUS | basement | alexa_devices | 14 |
| BE11000 | office | upnp | 17 |
| Bedroom | bedroom | ecobee | 2 |
| Bedroom Ceiling Fan | bedroom | bond | 3 |
| Bedroom CRU | bedroom | alexa_devices | 15 |
| Bedroom Fan Light 1 | not_in_use_right_now | tradfri | 1 |
| Bedroom Fan Light 2 | not_in_use_right_now | tradfri | 1 |
| Bedroom Headboard Light | bedroom | wyzeapi | 1 |
| Bedroom HomePod | bedroom | music_assistant | 2 |
| Bedroom HomePod | bedroom | apple_tv | 2 |
| Bedroom Remote | bedroom | tradfri | 1 |
| BERKSWELL | office | synology_dsm | 33 |
| BERKSWELL (Drive 1) | office | synology_dsm | 5 |
| BERKSWELL (Drive 2) | office | synology_dsm | 5 |
| BERKSWELL (Drive 3) | office | synology_dsm | 5 |
| BERKSWELL (Drive 4) | office | synology_dsm | 5 |
| BERKSWELL (Volume 1) | office | synology_dsm | 6 |
| BLE ADV Ceiling Fan / Lamps | Unassigned | marketplace | 2 |
| Booth Fan | not_in_use_right_now | wyzeapi | 1 |
| Booth Light | office | tplink | 9 |
| Cat Feeder Alpha | kitchen | tuya | 6 |
| Cat Feeder Bravo | kitchen | tuya | 6 |
| Channel 1 | front_porch | tuya | 1 |
| Channel 2 | front_porch | tuya | 1 |
| Channel 3 | front_porch | tuya | 1 |
| China Cabinet | living_room | tplink | 6 |
| Christmas Tree Plug | living_room | tplink | 6 |
| Claude AI Task | office | anthropic | 1 |
| Claude conversation | office | anthropic | 1 |
| Closet | closet | ecobee | 2 |
| Closet 59B | closet | alexa_devices | 14 |
| Closet Ceiling Fan | closet | bond | 5 |
| Closet Fan Light 1 | closet | tradfri | 1 |
| Closet Fan Light 2 | closet | tradfri | 1 |
| Closet HomePod | closet | music_assistant | 2 |
| Closet HomePod | closet | apple_tv | 2 |
| Living Room AVR | living_room | denonavr | 1 |
| Denon AVR-S720W | living_room | music_assistant | 2 |
| Dining Robovac | dining_room | robovac_mqtt | 65 |
| Dining Room Ceiling Fan | dining_room | bond | 5 |
| Dining Room Fan Light 1 | dining_room | tradfri | 1 |
| Dining Room Fan Light 2 | dining_room | tradfri | 1 |
| dns.google | Unassigned | ping | 7 |
| Downstairs | Unassigned | alexa_devices | 3 |
| Dresser Light | bedroom | tradfri | 1 |
| DynaNode | office | wyzeapi | 1 |
| Envoy 202228047654 | side_yard | enphase_envoy | 31 |
| EVERSWEET SOLO 2A | kitchen | petkit | 15 |
| Flume Bridge Home | basement | flume | 1 |
| Flume Sensor Home | basement | flume | 11 |
| Front Porch Light 1 | front_porch | tradfri | 1 |
| Front Porch Light 2 | front_porch | tradfri | 1 |
| Front Trees | front_yard | bhyve | 10 |
| Front Yard Sprinkler | front_yard | bhyve | 12 |
| Gateway | office | tradfri | 0 |
| Google Translate en com | Unassigned | google_translate | 1 |
| Guest Bath HomePod | basement | music_assistant | 2 |
| Guest Bath HomePod | guest_bath | apple_tv | 2 |
| Guest Room | basement | ecobee | 2 |
| Guest Room (3223) | guest_room | music_assistant | 2 |
| Guest Room 1PF | guest_room | alexa_devices | 14 |
| Guest Room Craft Desk | guest_room | wyzeapi | 1 |
| Guest Room HomePod | guest_room | music_assistant | 2 |
| Guest Room HomePod | guest_room | apple_tv | 2 |
| Guest Room Wall Lights | guest_room | tplink | 6 |
| Gym Apple TV | gym | apple_tv | 3 |
| Gym Apple TV | gym | music_assistant | 2 |
| Gym Fans | gym | wyzeapi | 1 |
| Gym Light | basement | tplink | 6 |
| Gym Soundbar | gym | alexa_devices | 11 |
| Gym TV | gym | webostv | 2 |
| HA-MCP — Manage Home Assistant with AI | Unassigned | marketplace | 2 |
| HA-MCP Server | Unassigned | ha_mcp_tools | 2 |
| HASS Bridge:  Living Room AVR (Denon AVR S720W) (Living Room AVR) | Unassigned | homekit | 0 |
| HASS Bridge: Gym TV (Gym TV) | Unassigned | homekit | 0 |
| HASS Bridge: Light (HASS Bridge AX) | Unassigned | homekit | 0 |
| HASS Bridge: Living Room TV (Living Room TV) | Unassigned | homekit | 0 |
| HASS Bridge: Multi (HASS Bridge 15) | Unassigned | homekit | 0 |
| HASS Bridge: Robovac | Unassigned | homekit | 0 |
| HASS Bridge: Script (HASS Bridge ET) | Unassigned | homekit | 0 |
| HASS Bridge: Switch (HASS Bridge YS) | Unassigned | homekit | 0 |
| HP ENVY 6400 series | office | ipp | 4 |
| HP LaserJet M207-M212 | office | ipp | 3 |
| Hydra | living_room | tplink | 6 |
| Impossible Wellington | front_yard | met | 1 |
| Inverter 202231172445 | roof | enphase_envoy | 13 |
| Inverter 202231186351 | roof | enphase_envoy | 13 |
| Inverter 202231186695 | roof | enphase_envoy | 13 |
| Inverter 202231187135 | roof | enphase_envoy | 13 |
| Inverter 202231189484 | roof | enphase_envoy | 13 |
| Inverter 482213080108 | roof | enphase_envoy | 13 |
| Inverter 482213081167 | roof | enphase_envoy | 13 |
| Inverter 482213081792 | roof | enphase_envoy | 13 |
| Inverter 482312007710 | roof | enphase_envoy | 13 |
| Inverter 482312007817 | roof | enphase_envoy | 13 |
| Inverter 482312007895 | roof | enphase_envoy | 13 |
| Inverter 482312007976 | roof | enphase_envoy | 13 |
| Inverter 482312072001 | roof | enphase_envoy | 13 |
| Inverter 482312072002 | roof | enphase_envoy | 13 |
| Inverter 482312072101 | roof | enphase_envoy | 13 |
| Inverter 482312072113 | roof | enphase_envoy | 13 |
| Inverter 482312072135 | roof | enphase_envoy | 13 |
| Inverter 482312072153 | roof | enphase_envoy | 13 |
| Inverter 482312072176 | roof | enphase_envoy | 13 |
| Inverter 482312072187 | roof | enphase_envoy | 13 |
| Jen Light | bedroom | tradfri | 1 |
| Jen’s MacBook Air | Unassigned | music_assistant | 2 |
| Jewish Calendar | Unassigned | jewish_calendar | 29 |
| Kitchen 5TG | kitchen | alexa_devices | 15 |
| Kitchen Cabinet | not_in_use_right_now | wyzeapi | 2 |
| Kitchen Counter Light 1 | kitchen | tplink | 9 |
| Kitchen Counter Light 2 | kitchen | tplink | 9 |
| Kitchen Counter Light 3 | kitchen | tplink | 9 |
| Kitchen HomeView | kitchen | music_assistant | 2 |
| Kitchen Sink Light | kitchen | tradfri | 1 |
| Kitchen Table Light | kitchen | tradfri | 1 |
| Laundry Robovac | basement | robovac_mqtt | 65 |
| Laundry Room 605 | basement | alexa_devices | 14 |
| Laundry Room HomePod | basement | music_assistant | 2 |
| Laundry Room HomePod | laundry_room | apple_tv | 2 |
| Living Room Apple TV | living_room | music_assistant | 2 |
| Living Room Remote | living_room | tradfri | 1 |
| Living Room Table Lamp | living_room | tradfri | 1 |
| Living Room TV | living_room | webostv | 2 |
| Lounge | Unassigned | music_assistant | 2 |
| Lounge | lounge | apple_tv | 2 |
| Lounge | Unassigned | music_assistant | 2 |
| Lounge D21 | lounge | alexa_devices | 14 |
| Lounge HomePod | Unassigned | music_assistant | 2 |
| Main Bath AXU | main_bath | alexa_devices | 14 |
| Main Bath HomePod | main_bath | music_assistant | 2 |
| Main Bath HomePod | main_bath | apple_tv | 2 |
| Main Floor | Unassigned | alexa_devices | 3 |
| MiMOLETTE | office | icloud | 21 |
| MiMOLETTE | office | music_assistant | 2 |
| My Bridge | closet | bond | 0 |
| My e3lite | basement | ecobee | 8 |
| Office | office | ecobee | 2 |
| Office 5A1 | office | alexa_devices | 14 |
| Office Andrew Desk | not_in_use_right_now | tradfri | 1 |
| Office Ceiling Fan | office | ble_adv | 4 |
| Office HomePod | office | music_assistant | 2 |
| Office HomePod | office | apple_tv | 2 |
| Office Jen Desk | office | tradfri | 1 |
| Office Remote | office | tradfri | 1 |
| OMNIMVR3 | carport | ha_kia_hyundai | 43 |
| OpenAI Tunnel for HA-MCP | Unassigned | marketplace | 2 |
| OpenAI Tunnel for HA-MCP | Unassigned | hass_codex_tunnel_mcp | 16 |
| Outdoor Plug 7C78B2612FA4 | carport | wyzeapi | 5 |
| Outdoor Plug 7C78B26150DF | side_yard | wyzeapi | 5 |
| Outdoor Smart Plug | front_yard | tuya | 0 |
| Petkit | Unassigned | marketplace | 2 |
| Petkit MQTT | kitchen | petkit | 1 |
| Refrigerator | kitchen | lg_thinq | 14 |
| Ting Fire Sensor | closet | whisker_ting | 31 |
| ROMANO | office | synology_dsm | 40 |
| ROMANO (Drive 1) | office | synology_dsm | 5 |
| ROMANO (Drive 2) | office | synology_dsm | 5 |
| ROMANO (Drive 3) | office | synology_dsm | 5 |
| ROMANO (Drive 4) | office | synology_dsm | 5 |
| ROMANO (Volume 2) | office | synology_dsm | 6 |
| shellyplugusg4-98c37701aa8c | office | shelly | 27 |
| shellyplugusg4-98c37701aa8c (98:C3:77:01:AA:8E) | office | bluetooth | 0 |
| Smart Bridge | Unassigned | tuya | 0 |
| Snug Ceiling Lights | lounge | tplink | 6 |
| Stereo Cabinet Lamp | living_room | tradfri | 1 |
| Sun | Unassigned | sun | 9 |
| TiLSiT | office | icloud | 21 |
| TiLSiT | Unassigned | music_assistant | 2 |
| TiLSiT | Unassigned | music_assistant | 2 |
| TILSIT -- LEAVE ON! | office | tplink | 6 |
| Deck Plug | deck | tplink | 8 |
| Deck Plug 1 | deck | tplink | 1 |
| Deck Plug 2 | deck | tplink | 1 |
| TP-LINK_Smart Plug_696C | Unassigned | tplink | 8 |
| TP-LINK_Smart Plug_696C Front Porch Plug 1 | Unassigned | tplink | 1 |
| TP-LINK_Smart Plug_696C Front Porch Plug 2 | Unassigned | tplink | 1 |
| Upstairs | Unassigned | alexa_devices | 3 |
| Wake on LAN 4c:ba:d7:df:7b:22 | Unassigned | wake_on_lan | 1 |
| Wi-Fi Hub | office | bhyve | 1 |
| Window Kitty | jennifer_s_house | wyzeapi | 3 |
| Wyze Notifications | office | wyzeapi | 1 |

| Apple Home room and accessory | Bridge | Reachability | HA exact-name candidate |
| --- | --- | --- | --- |
| Side Yard / Side Yard Lights | HASS Bridge YS | true | Unresolved |
| Living Room / Hydra | HASS Bridge YS | true | switch.living_room_hydra (off) |
| Living Room / Living Room Apple TV | HASS Bridge 15 | true | media_player.living_room_apple_tv (unavailable) |
| Living Room / China Cabinet | HASS Bridge YS | true | switch.living_room_china_cabinet (on) |
| Living Room / Living Room AVR | Unbridged | true | media_player.living_room_denon_avr_s720w (off) |
| Living Room / Christmas Tree Plug | HASS Bridge YS | true | switch.living_room_christmas_tree (on) |
| Living Room / Stereo Cabinet Lamp | HASS Bridge AX | true | light.living_room_stereo_cabinet_lamp (on) |
| Living Room / 3317 Front Door Cam Power | HASS Bridge 15 | true | switch.living_room_3317_front_door_cam_power (on) |
| Living Room / Living Room TV | Unbridged | true | media_player.living_room_lg_webos_tv_oled55c2pua (off) |
| Living Room / Living Room Table Lamp | HASS Bridge AX | true | light.living_room_living_room_table_lamp (on) |
| Living Room / 3317 Front Door Cam Notifications | HASS Bridge YS | true | switch.living_room_3317_front_door_cam_notifications (off) |
| Living Room / Living Room Echo Glow | HASS Bridge AX | true | Unresolved |
| Living Room / 3317 Front Door Cam Motion Detection | HASS Bridge YS | true | switch.living_room_3317_front_door_cam_motion_detection (off) |
| House Controls / Start Work | HASS Bridge ET | true | automation.start_work (on), script.start_work (off) |
| House Controls / HA Invoke Bed Prep | HASS Bridge ET | true | Unresolved |
| House Controls / My e3lite Auxiliary heat only | HASS Bridge 15 | true | switch.basement_my_e3lite_auxiliary_heat_only (off) |
| House Controls / Wyze Notifications | HASS Bridge YS | true | switch.office_wyze_notifications (off) |
| House Controls / HA Invoke Goodnight | HASS Bridge ET | true | Unresolved |
| House Controls / HA Invoke Cleaning Lights | HASS Bridge ET | true | script.cleaning_lights (off) |
| House Controls / HA Invoke Arrival Mode | HASS Bridge ET | true | script.arrive_home (off) |
| House Controls / Away Mode | HASS Bridge 15 | true | input_boolean.away_mode (off) |
| House Controls / HA Invoke Cleaning Done | HASS Bridge ET | true | script.cleaning_done (off) |
| House Controls / Dining Room Cleaning | HASS Bridge ET | true | script.dining_room_cleaning (off) |
| House Controls / Toggle Christmas Lights | HASS Bridge ET | true | script.christmas_tree (off) |
| House Controls / Trigger Cat Feeders | HASS Bridge ET | true | Unresolved |
| House Controls / Laundry Cleaning | HASS Bridge ET | true | script.laundry_cleaning (off) |
| House Controls / HA Invoke Good Morning | HASS Bridge ET | true | Unresolved |
| House Controls / HA Invoke Connection Check | HASS Bridge ET | true | script.verify_connection (off) |
| House Controls / HA Invoke Departure Mode | HASS Bridge ET | true | script.leave_home (off) |
| House Controls / Dining Room Lights Toggle | HASS Bridge ET | true | Unresolved |
| House Controls / Gym Lights Toggle | HASS Bridge ET | true | Unresolved |
| House Controls / Closet Fan Lights Toggle | HASS Bridge ET | true | Unresolved |
| House Controls / Guest Room Lights Toggle | HASS Bridge ET | true | Unresolved |
| House Controls / HA Invoke Vehicle Climate | HASS Bridge ET | true | Unresolved |
| House Controls / Office Desk Lights Toggle | HASS Bridge ET | true | Unresolved |
| House Controls / Siri Bridge Verification | HASS Bridge ET | true | script.siri_bridge_verification (off) |
| Office / Office Occupancy | HASS Bridge 15 | true | binary_sensor.office_office_occupancy (off) |
| Office / BERKSWELL Security status | HASS Bridge 15 | true | binary_sensor.office_berkswell_security_status (off) |
| Office / Office Andrew Desk | HASS Bridge AX | true | light.office_office_andrew_desk (unavailable) |
| Office / Office Ceiling Fan | HASS Bridge 15 | true | Unresolved |
| Office / Booth Light | HASS Bridge AX | true | light.office_booth_light (on) |
| Office / ROMANO Security status | HASS Bridge 15 | true | binary_sensor.office_romano_security_status (off) |
| Office / Booth Fan | HASS Bridge YS | true | switch.office_booth_fan (unavailable) |
| Office / Wi-Fi Hub Connected | HASS Bridge 15 | true | binary_sensor.office_wi_fi_hub_connected (on) |
| Office / Office Temperature | HASS Bridge 15 | true | sensor.office_office_temperature (68.7) |
| Office / Office Jen Desk | HASS Bridge AX | true | light.office_office_jen_desk (on) |
| Office / DynaNode | HASS Bridge 15 | true | switch.office_dynanode (on) |
| Office / Office Ceiling Light | HASS Bridge AX | true | Unresolved |
| Closet / Ting Fire Sensor Power Quality Hazard | HASS Bridge 15 | true | binary_sensor.closet_ting_fire_sensor_power_quality_hazard (off) |
| Closet / Closet Temperature | HASS Bridge 15 | true | sensor.closet_closet_temperature (66.8) |
| Closet / Closet Occupancy | HASS Bridge 15 | true | binary_sensor.closet_closet_occupancy (on) |
| Closet / Ting Fire Sensor Fire Hazard | HASS Bridge 15 | true | binary_sensor.closet_ting_fire_sensor_fire_hazard (off) |
| Closet / Closet Fan Light | HASS Bridge AX | true | Unresolved |
| Closet / Ting Fire Sensor Electrical Fire Hazard | HASS Bridge 15 | true | binary_sensor.closet_ting_fire_sensor_electrical_fire_hazard (off) |
| Closet / Andrew Rich | HASS Bridge 15 | true | person.andrew_rich (unknown) |
| Closet / Ting Fire Sensor Utility Fire Hazard | HASS Bridge 15 | true | binary_sensor.closet_ting_fire_sensor_utility_fire_hazard (off) |
| Closet / Ting Fire Sensor Frozen Pipe Risk | HASS Bridge 15 | true | binary_sensor.closet_ting_fire_sensor_frozen_pipe_risk (off) |
| Closet / Closet Fan Bulb 2 | HASS Bridge AX | true | Unresolved |
| Closet / HA-MCP | HASS Bridge 15 | true | person.ha_mcp (unknown) |
| Closet / MCP Tunnel User | HASS Bridge 15 | true | person.mcp_tunnel_user (unknown) |
| Closet / Ting Fire Sensor Power outage | HASS Bridge 15 | true | binary_sensor.closet_ting_fire_sensor_power_outage (off) |
| Closet / Ting Fire Sensor Learning Mode | HASS Bridge 15 | true | binary_sensor.closet_ting_fire_sensor_learning_mode (off) |
| Gym / Gym Apple TV | HASS Bridge 15 | true | media_player.gym_gym_apple_tv (off), remote.gym_gym_apple_tv (on), media_player.gym_apple_tv (unavailable) |
| Gym / Gym Lights | HASS Bridge YS | true | automation.gym_lights (on), script.gym_lights (off) |
| Gym / Gym Fans | HASS Bridge YS | true | switch.gym_gym_fans (off) |
| Gym / Gym Soundbar | HASS Bridge 15 | true | media_player.gym_gym_soundbar (idle) |
| Gym / Gym Apple TV | HASS Bridge 15 | true | media_player.gym_gym_apple_tv (off), remote.gym_gym_apple_tv (on), media_player.gym_apple_tv (unavailable) |
| Gym / Gym TV | Unbridged | true | media_player.gym_lg_webos_tv_55ef9500_ua (off) |
| Lounge / Snug Ceiling Lights | HASS Bridge AX | true | light.basement_snug_ceiling_lights (off) |
| Dining Room / Dining Room Fan Light 2 | HASS Bridge AX | true | light.dining_room_dining_room_fan_light_2 (off) |
| Dining Room / Dining Room Fan Light 1 | HASS Bridge AX | true | light.dining_room_dining_room_fan_light_1 (off) |
| Dining Room / Dining Robovac | HASS Bridge | true | vacuum.dining_room_dining_robovac (docked) |
| Laundry Room / 3317 Litter Box Cam Power | HASS Bridge 15 | true | switch.basement_3317_litter_box_cam_power (on) |
| Laundry Room / 3317 Litter Box Cam Motion Detection | HASS Bridge YS | true | switch.basement_3317_litter_box_cam_motion_detection (on) |
| Laundry Room / Laundry Robovac | HASS Bridge | true | vacuum.basement_laundry_robovac (docked) |
| Laundry Room / 3317 Litter Box Cam Notifications | HASS Bridge YS | true | switch.basement_3317_litter_box_cam_notifications (on) |
| Basement / My e3lite Temperature | HASS Bridge 15 | true | sensor.basement_my_e3lite_temperature (63.4) |
| Basement / My e3lite | HASS Bridge 15 | true | notify.basement_my_e3lite (unknown), climate.basement_my_e3lite (heat), weather.basement_my_e3lite (cloudy) |
| Basement / My e3lite Humidity | HASS Bridge 15 | true | sensor.basement_my_e3lite_humidity (47) |
| Carport / OMNIMVR3 Defroster | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_defroster (off) |
| Carport / OMNIMVR3 Remote Start | HASS Bridge 15 | true | button.carport_omnimvr3_remote_start (2026-12-17T22:59:52.226049+00:00) |
| Carport / Carport Lights | HASS Bridge YS | true | Unresolved |
| Carport / OMNIMVR3 Set Temperature | HASS Bridge 15 | true | sensor.carport_omnimvr3_set_temperature (72) |
| Carport / OMNIMVR3 Trunk | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_trunk (off) |
| Carport / OMNIMVR3 Engine | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_engine (off) |
| Carport / OMNIMVR3 Locked | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_locked (off) |
| Carport / OMNIMVR3 Charging | HASS Bridge 15 | true | switch.carport_omnimvr3_charging (unavailable), binary_sensor.carport_omnimvr3_charging (off) |
| Carport / OMNIMVR3 Door - Rear Left | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_door_rear_left (off) |
| Carport / OMNIMVR3 Climate | HASS Bridge 15 | true | climate.carport_omnimvr3_climate (off) |
| Carport / OMNIMVR3 Charging | HASS Bridge 15 | true | switch.carport_omnimvr3_charging (unavailable), binary_sensor.carport_omnimvr3_charging (off) |
| Carport / OMNIMVR3 Door - Front Left | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_door_front_left (off) |
| Carport / OMNIMVR3 Rear Window Heater | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_rear_window_heater (off) |
| Carport / OMNIMVR3 Front Defrost with Climate | HASS Bridge 15 | true | switch.carport_omnimvr3_front_defrost_with_climate (off) |
| Carport / OMNIMVR3 Hood | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_hood (off) |
| Carport / OMNIMVR3 Battery Preconditioning | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_battery_preconditioning (off) |
| Carport / OMNIMVR3 Steering Wheel Heater | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_steering_wheel_heater (off) |
| Carport / OMNIMVR3 HVAC | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_hvac (off) |
| Carport / OMNIMVR3 Plugged In | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_plugged_in (off) |
| Carport / OMNIMVR3 Steering Wheel Heat with Climate | HASS Bridge 15 | true | select.carport_omnimvr3_steering_wheel_heat_with_climate (On) |
| Carport / OMNIMVR3 Side Mirror Heater | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_side_mirror_heater (off) |
| Carport / OMNIMVR3 Tire Pressure - All | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_tire_pressure_all (off) |
| Carport / OMNIMVR3 Door - Rear Right | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_door_rear_right (off) |
| Carport / OMNIMVR3 Rear Defrost with Climate | HASS Bridge 15 | true | switch.carport_omnimvr3_rear_defrost_with_climate (off) |
| Carport / OMNIMVR3 Door - Front Right | HASS Bridge 15 | true | binary_sensor.carport_omnimvr3_door_front_right (off) |
| Front Porch / Front Porch Light 2 | HASS Bridge AX | true | light.front_porch_front_porch_light_2 (on) |
| Front Porch / 3317 Doorbell Cam Notifications | HASS Bridge YS | true | switch.front_porch_3317_doorbell_cam_notifications (unavailable) |
| Front Porch / Front Porch Light 1 | HASS Bridge AX | true | light.front_porch_front_porch_light_1 (on) |
| Deck / Deck Plug | HASS Bridge 15 | true | switch.deck_deck_plug (off) |
| Deck / Deck Plug 2 | HASS Bridge YS | true | Unresolved |
| Deck / Deck Plug 1 | HASS Bridge YS | true | Unresolved |
| Bedroom / Bedroom Headboard Light | HASS Bridge YS | true | switch.bedroom_bedroom_headboard_light (on) |
| Bedroom / Bedroom Fan Light 2 | HASS Bridge AX | true | light.bedroom_bedroom_fan_light_2 (unavailable) |
| Bedroom / Andrew Light | HASS Bridge AX | true | light.bedroom_andrew_light (on) |
| Bedroom / Bedroom Occupancy | HASS Bridge 15 | true | binary_sensor.bedroom_bedroom_occupancy (off) |
| Bedroom / Bedroom Temperature | HASS Bridge 15 | true | sensor.bedroom_bedroom_temperature (62.7) |
| Bedroom / Bedroom Fan Light 1 | HASS Bridge AX | true | light.bedroom_bedroom_fan_light_1 (unavailable) |
| Bedroom / Jen Light | HASS Bridge AX | true | light.bedroom_jen_light (on) |
| Bedroom / Dresser Light | HASS Bridge AX | true | light.bedroom_dresser_light (on) |
| Kitchen / Refrigerator Door | HASS Bridge 15 | true | binary_sensor.kitchen_refrigerator_door (off) |
| Kitchen / Kitchen Counter 1 | HASS Bridge AX | true | Unresolved |
| Kitchen / Refrigerator Sabbath | HASS Bridge 15 | true | binary_sensor.kitchen_refrigerator_sabbath (off) |
| Kitchen / Kitchen Counter 2 | HASS Bridge AX | true | Unresolved |
| Kitchen / Refrigerator Power saving mode | HASS Bridge 15 | true | binary_sensor.kitchen_refrigerator_power_saving_mode (on) |
| Kitchen / Kitchen Sink Light | HASS Bridge AX | true | light.kitchen_kitchen_sink_light (on) |
| Kitchen / Refrigerator Fresh air filter | HASS Bridge 15 | true | select.kitchen_refrigerator_fresh_air_filter (auto) |
| Kitchen / 3317 Kitchen Cam Notifications | HASS Bridge YS | true | switch.kitchen_3317_kitchen_cam_notifications (on) |
| Kitchen / 3317 Kitchen Cam Power | HASS Bridge 15 | true | switch.kitchen_3317_kitchen_cam_power (on) |
| Kitchen / Kitchen HomeView | HASS Bridge 15 | true | media_player.kitchen_homeview (idle) |
| Kitchen / Kitchen Cabinet | HASS Bridge AX | true | light.kitchen_kitchen_cabinet (unavailable) |
| Kitchen / Cat Feeder Bravo Feeding | HASS Bridge 15 | true | binary_sensor.kitchen_cat_feeder_bravo_feeding (off) |
| Kitchen / 3317 Kitchen Cam Motion Detection | HASS Bridge YS | true | switch.kitchen_3317_kitchen_cam_motion_detection (on) |
| Kitchen / Kitchen Table Light | HASS Bridge AX | true | light.kitchen_kitchen_table_light (on) |
| Kitchen / Kitchen Counter 3 | HASS Bridge AX | true | Unresolved |
| Kitchen / Cat Feeder Alpha Feeding | HASS Bridge 15 | true | binary_sensor.kitchen_cat_feeder_alpha_feeding (off) |
| Guest Room / Guest Room Temperature | HASS Bridge 15 | true | sensor.basement_guest_room_temperature (61.7) |
| Guest Room / Guest Room Wall Lights | HASS Bridge AX | true | light.basement_guest_room_wall_lights (off) |
| Guest Room / Guest Room Craft Desk | HASS Bridge YS | true | switch.guest_room_guest_room_craft_desk (off) |
| Guest Room / Guest Room -3223 | HASS Bridge 15 | true | media_player.guest_room_3223 (unavailable) |
| Guest Room / Guest Room Occupancy | HASS Bridge 15 | true | binary_sensor.basement_guest_room_occupancy (off) |
| Front Yard / Front Yard Sprinkler Front Yard zone | HASS Bridge 15 | true | valve.front_yard_front_yard_sprinkler_front_yard_zone (unavailable) |
| Front Yard / Front Trees Zone | HASS Bridge 15 | true | valve.front_yard_front_trees_zone (closed) |
| Front Yard / Front Yard Sprinkler Fault | HASS Bridge 15 | true | binary_sensor.front_yard_front_yard_sprinkler_fault (unavailable) |
| Front Yard / Outdoor Plug 7C78B26150DF Side Yard Plug 1 | HASS Bridge YS | true | switch.front_yard_wyze_plug_outdoor_side_yard_plug_1 (on) |
| Front Yard / Front Trees Fault | HASS Bridge 15 | true | binary_sensor.front_yard_front_trees_fault (off) |
| Front Yard / Outdoor Plug 7C78B2612FA4 Carport Plug 1 | HASS Bridge YS | true | switch.front_yard_wyze_plug_outdoor_carport_plug_1 (on) |
| Back Yard / Back Tree Back Yard zone | HASS Bridge 15 | true | valve.back_yard_back_tree_back_yard_zone (closed) |
| Back Yard / Back Tree Fault | HASS Bridge 15 | true | binary_sensor.back_yard_back_tree_fault (off) |

- The three Alexa doorbell-source triggers resolve to mkZense IFTTTrigger endpoints. Trigger 3 feeds Groundhog Day, Trigger 1 enables the menorah routine, and Trigger 2 disables it. This establishes the Alexa half of those paths. The upstream IFTTT applet inventory is open.
- Four Alexa Atomi spotlights and the Atomi **warm** endpoint have no HA device-registry match by name, model, or manufacturer. All four spotlight IDs are listed in Goodnight Announced’s late light-off action. Pairing support needs exact model and vendor verification.
- Alexa returned 16 Echo/group/other registrations and 28 groups. Its legacy scene endpoint returned 100 entries, so possible truncation remains open. The connector has no authoritative account-level skill or Matter commissioner enumeration. Account settings and vendor inventory are still needed.
- HA reports the Morning Speaker Volume, Chanukah Sunset Reminder, and Christmas Tree Accent Light Sync automations enabled. Their saved trigger and action definitions are compared in Background schedule parity above.

## Follow-up verification and remaining prerequisites

- The original HomeKit MCP independently returned 197 accessory records after the four new switches were added, and listed 20 rooms. HomeClaw's earlier 147 records are the room-associated projection used above. These numbers have different coverage. The original connector was preserved.
- The Gym Apple TV accessories map by HomeKit serial to `media_player.gym_gym_apple_tv` and `media_player.gym_apple_tv`. At 15:58 Pacific, the Gym TV wake request produced one completed HDMI-CEC wake automation trace. The canonical Apple TV moved Off to Idle. The alternate stayed unavailable and the LG still reported Off. Returned the Apple TV to Off and confirmed both canonical devices reported Off. Keep the canonical entity and treat the alternate as a removal candidate once HomeView and Shortcut use are resolved. Physical LG power-on remains unverified.
- After restoring the two bedside lamps, both again reported their original 38/255 and 2702 K. Kitchen, living room and dining restoration matched all captured states. A new lookup returned entity-not-found for the removed temporary snapshot, as expected.
- Four Atomi spotlight state queries returned `ENDPOINT_UNREACHABLE`. Alexa's device list still carries their registrations. Inspect physical power and the model in the Atomi vendor app before classifying as retired or unsupported. The Alexa scene named **warm** is a separate virtual entry.
- The two unavailable Bedroom Fan Lights were identified as retired in the prior lighting tests, though their native group still lists them. The Office Andrew Desk light is assigned to the not-in-use area. The fourth unavailable light is Kitchen Cabinet, which still needs physical identity and intended-use confirmation.
- A fresh office occupancy read showed occupied. The vacant Cleaning Done test was deferred. Feed Cats and Warm Car were not invoked in this session.
- HomeClaw listed 12 native groups. No group named **Living Room Lights** appeared in this view or the exact HA search. Confirm how that control appears in the household UI, and retain the underlying controls while resolving the discrepancy.
- Siri acceptance needs a household HomePod roster. HA lists paired media-integration representations for Bedroom, Office, Guest Room, Guest Bath, Closet, Main Bath, and Laundry Room. Laundry's two endpoints were unavailable and unknown. Earlier physical tests also used a Lounge HomePod. Confirm actual installed listeners and include each in-use unit.
- Direct HA reads confirmed the emergency outlet was On with cloud connectivity. A direct SSH check to the HA host returned no route from this shell. Existing remote access remained readable through HA. The fallback still needs verification from the owner's intended client with the media server unavailable. No outlet power cycle was performed.

| Original HomeKit MCP room | Accessory records |
| --- | --- |
| Back Yard | 2 |
| Basement | 3 |
| Bedroom | 8 |
| Carport | 25 |
| Closet | 14 |
| Deck | 3 |
| Default Room | 46 |
| Dining Room | 3 |
| Front Porch | 3 |
| Front Yard | 6 |
| Guest Room | 5 |
| Gym | 6 |
| House Controls | 27 |
| Kitchen | 16 |
| Laundry Room | 4 |
| Living Room | 12 |
| Lounge | 1 |
| Office | 12 |
| Side Yard | 1 |

### Coordinated owner session

- At a normal feeding and with idle EV climate, check Feed Cats and Warm Car voice execution once each. Observe actual behavior and check HA execution timestamps before repeating. Check Cleaning Done when the office is naturally vacant.
- Run the retained phrases and representative lighting/scene repeats from each in-use HomePod, with listener, responder, visible latency and HA timestamps. Open HomeView to check Start Work after the accessory rename and identify any other controls it or household members use. Look at personal automations and Shortcut consumers before hiding or removing dependencies.
- Open Alexa and the vendor apps for enabled skills, commissioned Matter bridges, IFTTT applets and the Atomi equipment identity. Confirm the emergency control is reachable on the intended client independently of the media server. Resolve optional occupancy simulation and whether Network Check or Chanukah needs a phone delivery channel.
- Stage Alexa disables after core acceptance. Keep a per-batch undo list. Seek one retirement decision only after a successful reversible trial. Keep audio follow-up separate.

## Resumed run

- Acceptance now uses normal household timing. Two direct Bedside scene invocations about 1.08 seconds apart each completed one HA trace. The original HomeKit script switch accepted the second invocation before its [built-in 10-second reset](https://github.com/home-assistant/core/blob/2026.12.2/homeassistant/components/homekit/type_switches.py). The first sub-second stress pair overlapped a running script. A bounded queue was tested and then reverted after the owner clarified the realistic test scope. All four lighting script hashes and original single-run modes were verified restored. Both bedside bulbs read their starting 38/255 and 2702 K.
- The native Home app shows eight HomePods in Bedroom, Closet, Guest Bath, Guest Room, Laundry Room, Lounge, Office and Main Bath. It also shows the Kitchen HomeView. The active Home hub is Living Room Apple TV, with automatic selection enabled. The Laundry HomePod appeared in Home even though its HA media endpoints need reconciliation.
- Home's Living Room page shows individual lights and an aggregate Lights category chip. No named Living Room Lights accessory group was found. Echo Glow showed No Response in that room. Leave these room controls in place until their use and the Glow's bridge dependency are confirmed.
- In the native Home app, **Add to Home View** read Off for the four new lighting switches after the staged UI changes. They remain in House Controls. HomeClaw verified all four original scene IDs and one saved On action each after the visibility changes. Physical Kitchen HomeView scene visibility still needs a check. Leave older working triggers' visibility as configured until their direct use is checked.
- The Mac Shortcuts app showed six personal automations and all six Mac toggles Off. Thursday Trash Alert was one of them. None invoked the deprecated feeding Shortcut. Its preview still contains a direct toggle of Trigger Cat Feeders. Opening Trash Alert via the grid attempted the Intercom action and macOS rejected it as unsupported. No Intercom delivery was verified. The iPhone and other household account remain outside this Mac audit.
- ROMANO answered the direct LAN HA API request from MIMOLETTE with HTTP 401, confirming the endpoint is reachable without the connector tunnel. The mDNS hostname did not resolve in the probe window. An authenticated HA connector read confirmed the emergency outlet was still On, and no power change was made. Verify authenticated access from the intended recovery device before removing the Alexa fallback.
- The emergency outlet's live device entry is a TP-Link HS103 attached to a loaded `tplink` configuration entry with `local_polling` connectivity. Its On state had a fresh poll at 19:42 Pacific. HA runs on ROMANO and the TP-Link integration polls the outlet over the LAN. This verifies the read path at both ends without involving Alexa or requiring the powered media server as a control intermediary. No media-server outage or outlet write was induced. The intended recovery client's sign-in and reachability check remains open. [TP-Link Smart Home integration](https://www.home-assistant.io/integrations/tplink/#data-updates)
- The Wyze Carport and Side Yard outlet pairs match Alexa hardware identifiers and channel numbers. The TP-Link Deck and Front Porch pairs also match by distinct model and paired channel names. Their HA switches returned usable states. The household loads on those channels still need confirmation before cycling any outdoor outlet.
- Both Tuya feeder registrations match HA per-device controls. Alexa also has a combined virtual feeder entry. No feeding was invoked. Four ecobee satellite temperature values reported fresh updates in HA. The Wyze doorbell battery and Tuya feeder battery values were stale even though the entities returned readings. The LG refrigerator returned filter and target-temperature states.
- The two Resideo L1 leak detectors have a configured HA IFTTT relay that posts a secondary persistent notification. No detector entity or retained recent automation trace established full sensor-to-HA delivery. Keep native vendor alerts and separate the leak relay from the three Alexa virtual-doorbell applets when reviewing IFTTT.
- The three legacy iRobot vacuum names have no exact HA entity matches or loaded Roomba integration. Confirm whether they are still in use before planning onboarding. The Eufy duplicates remain separately accounted for. The LiveKey garage scenes and generic Tuya switches still need a physical identity and household-use check.

### Owner decisions and camera follow-up

- Owner confirmed the Atomi spotlights, LiveKey garage integration, and iRobot equipment are gone. Mark their Alexa entries as retired-equipment residue rather than onboarding candidates. Their Alexa registrations remain available for the later retirement approval batch. Phone delivery is wanted as a follow-up, outside the present core gate.
- Owner confirmed that Harmony Kitty, called Window Kitty in HA and Alexa, is the same inactive camera at the owner's sister's house. Its camera, power, and siren are outside household testing, repair, and retirement scope.
- The three HA Tuya Channel 1–3 sockets are Front Porch candidates for the generic Alexa Switch 1–3 names. All three HA sockets are unavailable and no shared identifier confirmed the mapping. These are distinct from the working TP-Link Front Porch pair. Confirm the physical Tuya plug before any power or onboarding action.
- Owner confirmed IFTTT is still used for Wyze camera coverage and wants it replaced. Manual Arrive/Leave already controls HA's Wyze global notifications directly, without invoking the old Alexa URL switch. The loaded Wyze integration returned camera, power, and notification settings, but no Wyze camera-motion or doorbell-press event entity. The front-porch doorbell notification switch is currently unavailable. Apple Home exposes a notification switch for it rather than a doorbell trigger.
- The three in-use Wyze indoor camera records are model WYZE_CAKP2JFUS. The loaded Wyze integration is 0.1.42, whose registered platforms omit binary sensors. The upstream issue for this exact camera model also reports missing events even with that platform enabled. Camera streaming and notification control are therefore separate from the event sources needed for applet replacement. [Wyze integration platform registration](https://github.com/SecKatie/ha-wyzeapi/blob/v0.1.42/custom_components/wyzeapi/__init__.py) · [Upstream model issue](https://github.com/SecKatie/ha-wyzeapi/issues/783)
- An older Alexa snapshot had a Wyze doorbell press routine that adjusted both porch lights by +25 for one minute. That routine is absent from today's 36 registrations. Confirm if any active IFTTT applet still supplies that behavior. Browser access was unavailable when I attempted to find the signed-in IFTTT applet list. Exact trigger, camera, action and forwarding destination of each live applet remain the required input. Preserve active applets while testing replacements, including independent verification of the Resideo leak relay.
- The Living Room Apple TV is the active Apple Home hub. It may also route Thread if the model supports it. That role does not establish an Alexa Matter bridge. The owner is unaware of any other Matter bridge. [Apple home hub requirements](https://support.apple.com/en-us/102557)
- HA has a live WebOS reauthentication repair for Gym TV, consistent with the earlier incomplete HDMI-CEC wake test. The paired Gym Apple TV itself responded. The Laundry Robovac integration posted an actual station clean-water error today. That validates a native HA alert path for the in-use Eufy unit.
- Owner said the office will be naturally vacant starting at 5 p.m. Pacific, and authorized the Cleaning Done test then. Recheck the occupancy sensor immediately before invoking and restore the captured lighting states afterward.

### Cleaning Done vacancy test passed

- The office occupancy sensor cleared at 17:21:29 Pacific and was still clear at the test. All three office lights started Off. After taking a 25-target HA snapshot, I switched on only the Booth Light to provide a visible state transition.
- The native Cleaning Done scene executed at 17:31:16. HA trace `799e3c2ba83d5d50e1dc8b3a89a26efa` completed once. The vacancy condition read Off and the chosen branch called `light.turn_off` for all three office lights. Recorder history shows the Booth Light Off at 17:31:17.473, about 0.85 seconds after the script started. The other two remained Off. The Christmas accent stayed On while its plug was powered.
- A fresh HomeKit characteristic read confirmed the Cleaning Done switch returned to Off. Readback matched all 25 captured starting states and lighting setpoints within device rounding. The temporary snapshot was deleted after restoration. The natural-vacancy branch is accepted. Spoken Siri timing and response behavior remain part of household acceptance.

### Household acceptance around 7 p.m. Pacific

The owner selected approximately 7 p.m. Pacific on December 17. This is a coordinated test window. Device actions with physical effects require the conditions below.

| Check | What to observe |
| --- | --- |
| Siri routing | Start with one familiar room light and one retained scene on each in-use HomePod at normal conversational pace. Record the listener, responder, visible effect, approximate elapsed time after the phrase, and any filler or error. Check whether the scene and HA execution timestamps both advance. |
| Phrase coverage | Check Closet, Start Work, Office Lights, Guest Room Lights, Gym Lights, Bedside Lights, Kitchen Night Lights, Living Room Night Lights, TV Lights, Cleaning Lights, Cleaning Done, Good Morning, Bed Prep, Goodnight, Feed Cats, Warm Car and Network Check as timing permits. Use manual Home scenes for Arrive Home and Leave Home. Verify Dining Room Lights and Christmas Tree through their ordinary controls if used. |
| HomeView | Find Start Work and the four lighting scenes on Kitchen HomeView. Invoke a representative scene and record execution. Verify the scene remains visible if its dedicated switch tile is hidden. |
| Feed Cats | At the normal meal, use “Turn on Feed Cats” once. Observe both feeders and verify the script timestamp. If Siri gives an ambiguous answer, check the feeders and trace before retrying. |
| Warm Car | When climate is idle, invoke Warm Car once and verify climate and lock status in the Kia app. Check trace and timestamp before any retry. |
| Cleaning Done | The naturally vacant branch passed at 17:31 Pacific. During household acceptance, check the spoken phrase at a suitable time. |
| Emergency access | On the intended recovery device, open HA and locate TILSIT — LEAVE ON. Confirm current state and that the control is accessible without Alexa. Use the direct ROMANO route where the device can reach it. Keep outlet power On. |

Observed during the 7 p.m. window:

- **Kitchen Night Lights**. HA completed one script trace at 19:04:58 Pacific. HomeClaw observed the five lights reach 20% within its 19:04:58–59 event timestamps. The saved scene timestamp did not advance, so the invoking device, route and spoken feedback need owner confirmation.
- **Feed Cats**. HA completed one script trace at 19:21:13 Pacific. Both feeding sensors transitioned On once and returned to Off around 19:21:15. A fresh HomeKit read confirmed the bridged switch was Off. The saved Home scene timestamp did not advance. The feeding happened and should not be repeated for this meal. Siri resolution and the invoking device need owner confirmation.
- Device-side observations do not establish utterance-end timing. No additional scripted test run was observed among the 21 retained HA scripts through 19:36. TILSIT still read On. The acceptance group, including Warm Car, HomeView, and intended-client emergency access, remains open.

### Reversible Alexa-off trial sequence

Start after the required acceptance checks pass. Capture the currently enabled routine rows and their settings before each batch. The Alexa connector is read-only, so any disable or restore uses the native Alexa account UI.

1. Disable the two legacy 03:15 speaker routines together. Observe the next natural HA time-trigger trace and its idle decisions. Current HA traces demonstrate manual representative tests only. Restore the two original enabled states if the natural run or required room effect fails.
2. Disable Christmas Tree: Turned On and test one normal HA-controlled transition, then review the accent state and trace. HA has both On and Off event traces already. Restore the original Alexa routine if the replacement misses the normal physical effect.
3. Test manual Arrive Home and Leave Home and stage the old mode hooks only after deciding the occupancy simulation behavior. Verify climate and Wyze notification state and restore the household starting state after the test.
4. Disable equivalent voice routines after the accepted Siri/HomeView routes, then make Alexa unavailable reversibly while preserving registrations. Test representative voice, schedule, event and emergency access. Keep the seasonal and media-only dispositions explicit before disabling their dependencies. A failed batch goes back to its previous state.
5. After a passing trial, review the retirement set for routines, Echo registrations, skills, Matter and IFTTT links, and connector registrations. Preserve the Resideo IFTTT relay unless it has an independently proven replacement. Wait for the owner's retirement decision before removing registrations or account links.

### Cutover dependency audit

- A February 2025 IFTTT service email identifies two household Wyze applets by their Maker event names. `wyzecam_app_notifs_on` enabled Wyze app push notifications and `wyzecam_app_notifs_off` disabled them. The email describes a service outage at that date. It supplies exact historical wiring but no current activation status. [IFTTT service email](https://mail.google.com/mail/u/?authuser=andrew.rich%40gmail.com#all/194cb9c7ac4ece15)
- For that pair, the HA replacement is already wired. Leave Home turns on `switch.office_wyze_notifications` through `wyzeapi`, and Arrive Home turns it off. The old path ran through the Alexa virtual switch. Check the two applet names in the current IFTTT list and verify vendor notification behavior in the reversible trial before disabling them. Any other camera applet needs its own trigger/action mapping. The Resideo relay is a separate dependency.
- HA config search found five automations mentioning Alexa. In each, the mention was descriptive text for a migration to HA Assist and the configured trigger was native conversation. Searches for the sampled Echo names, aggregate announcement entity and Alexa integration domains found no saved script, automation or scene reference. That narrows the HA-side retirement check. It does not cover the Alexa account, provider settings, or personal automations.
- HA trace context for the evening Kitchen Night Lights and Feed Cats runs did not identify a user or parent context. Earlier direct Home scene runs had the same context shape. The comparison cannot establish the evening invocation route or spoken response.
- Live Lovelace inventory showed the generated default dashboard and one storage dashboard, Map, whose stored config is a strategy. No explicit card matched Alexa, the old Glow, either Gym Apple TV name, or the emergency plug. This checks saved dashboard configuration. Generated views may still show registry entities. The native `alexa_devices` integration remains loaded and is a cutover dependency to review, even though saved routine searches found no operational calls to it.
- Apple Home still lists Living Room Echo Glow on the broad Light bridge. Its HomeKit serial matches the former HA entity `light.living_room_living_room_echo_glow`, which now returns entity-not-found. No saved Home action in the captured dependency inventory or HA config search references that entity. The current tree automation toggles the Kasa plug and the separate HA LIFX sync follows it. Fresh HA reads show the plug On and the LIFX accent On. Treat the imported Echo Glow tile as stale and verify any HomeView or direct household use before removing it. Keep the LIFX path.
- Three extra House Controls switches were classified before narrowing the Script bridge. Dining Room Cleaning and Laundry Cleaning call the respective vacuum automations with conditions enforced and are separate direct controls. Retain pending manual-use confirmation. Siri Bridge Verification only creates a diagnostic HA notification, with no actuator action or saved HA config consumer found. It can be hidden or excluded after acceptance if the diagnostic is no longer needed. The HomeView media entity's HA references are Morning Speaker Volume and Network Check. Those references cannot determine the physical HomeView's scene or accessory tiles.
- An evening attempt to inspect Apple Home Activity hit a native window capture error after reconnecting. No Home Activity attribution could be obtained. HomeClaw and HA remain usable for saved scene and execution reads.
- HA backup inventory shows the December 17 automatic archive completed at 05:02 Pacific, protected at the local and both configured Synology locations. It contains HA configuration and recorder history and predates this evening's edits. The next automatic backup is scheduled for December 18 at approximately 04:55 Pacific. The documented December 15 restore drill succeeded in the isolated lab with authentication, configuration validation, recorder integrity and sample historical reads. See [Foundation restore drill](foundation-next-stage.md#publication-and-restore-drill). No additional snapshot was requested or needed for today's reversible steps.
- Compared the oldest available per-edit backup for each of the four lighting scripts against live HA config. All four diffs were empty, independently confirming that the temporary queue experiment was fully reverted. Keep the saved Home actions and prior bridge filters as the scoped rollback for the next UI or export batch.

## December 18 narrow Alexa batch and LIFX repair

- The live Alexa inventory still has 36 routines, 26 enabled. The following named routines are suitable for an individually reversible disable batch. The two Morning Volume routines send only a 30% volume command. The HA scheduler fired naturally at 03:15:00 Pacific today, passed both idle conditions, and completed both 30% actions. The two Menorah enable/disable routines only manage the already-disabled Alexa reminder. HA handles the eight seasonal boundaries and the owner deferred phone delivery. `x closet lights` and `x cleaning lights` only adjust Echo listening volume and speak a Siri command, and both have prior confirmed native voice paths. Resume the remaining acceptance separately, including room-by-room routing. The Alexa connector cannot disable routines and no routine state was changed.
- Hold **Christmas Tree: Turned On** until the LIFX is observed over the delayed failure window. The live historical Alexa action commands 30% on its accent target, and HA's current independent tree path uses the Luna.
- A live Technicolor Christmas trace at 07:57 Pacific failed at the added `lifx.set_state` step with `expected int at 'zones[0]'`. A space-separated zones string is invalid. The two later palette actions also specified 100% brightness per color. The edited hourly loop would have reapplied those values if it passed the first step. HA history does not retain the brightness attributes needed to timestamp the original late jump.
- Saved and read back Technicolor Christmas config hash `5300ab512a13f3f7`. It paints the existing seven jewel tones at 30%, then starts the same firmware-native Morph palette once, at the current five-second speed. It removes the invalid zone write and hourly loop. The former config was captured by HA per-edit rollback. No light command was sent during the edit. The causal distinction remains open between an independent firmware or other-source brightness change and the saved 100% palette values. Test initial colors and brightness under observation, then compare a normal run beyond an hour.

### December 18 observed Luna run

- After the owner changed the Alexa routines, the live connector showed both `x closet lights` and `x cleaning lights` Disabled. It no longer returned **Christmas Tree: Turned On**, either Morning Volume routine, or either Menorah toggle routine. `Startseite` remains a connector-only HOME entry with a DoNothing action and is absent in the owner's app. Leave it alone. A subsequent Apple Home Christmas Tree Off/On cycle turned both devices Off, then both On with Morph. Luna diagnostics reported pixel brightness counts `{"0":4,"40":31}`. Both devices were left On.

- The owner moved the powered Luna into the office. Before invoking the accent script, HA reported old Morph active and brightness 255/255. At 13:42:25 Pacific the 30% script completed once. The owner saw the colors moving and requested a slight brightness increase.
- Saved a 40% palette in both actions, preserving hue, saturation, Kelvin, and the five-second Morph speed. Live script hash `1d414e76517624a0`. The 13:44:01 Pacific invocation completed once. The tree plug stayed On and was not actuated during the accent-only tests.
- The normal HA entity reports a single color of brightness zero. The LIFX integration diagnostic exposes 35 pixel colors. The first 40% sample showed 31 at 40% and four dark, with firmware effect code 2, Morph. Use pixel brightness distribution and effect status for the soak, with the owner's visual comparison as the check on perceived brightness.
- The owner confirmed 40% looks right. Treat that as the accepted setpoint and leave the fixture running uninterrupted through the one-hour failure window.
- Completed a 66-minute, 31-second run from 13:44:01 to 14:50:32 Pacific. Five diagnostic samples, including one past the reported one-hour window, all showed Morph active, 31 pixels at 40%, four dark, and varied hues. The completed 13:44 script trace remained the latest run and the saved script hash was still `1d414e76517624a0`. The Luna stayed running. This passes the observed office test window. A normal tree Off/On transition after moving the Luna back is still open before disabling the legacy Alexa routine.
- The owner subsequently confirmed the colors were still moving at the desired brightness, without a reset to white or full brightness. At 15:01:52 Pacific, about 78 minutes after startup, a read-only diagnostic still showed Morph, 31 pixels at 40%, and four dark. No light command was sent for this follow-up.
- After the Luna went back under the tree, exercised the saved Apple Home Christmas Tree scene twice at normal pace. At 15:06:53 Pacific the plug turned Off and HA's Off branch turned the Luna Off. At 15:07:02 the plug turned On, the On branch called Technicolor Christmas once, and the Luna resumed Morph. A fresh read found 31 pixels at 40% and four dark, and the Apple Home trigger switch returned to Off. The tree and Luna were left On, matching the starting power state. This makes **Christmas Tree: Turned On** ready for a reversible disable. The legacy routine was still enabled during this check, so the first post-disable tree cycle remains the no-Alexa regression.

### December 18 household execution evidence

The owner confirmed all three routines below worked as expected in normal use and were invoked directly via Siri: “feed the cats,” “start work,” and “warm up the car.” This verifies Siri-to-HA behavior for all three phrases. The saved Home scene timestamp does not establish whether Siri selected the scene or its bridged control.

Live Alexa readback already shows `x feed the cats` Disabled. `warm up the car` and `start work` are still enabled and can be disabled as a reversible batch. Start Work SiriusXM 1st Wave and legacy spoken content remain deferred.

The owner then disabled the remaining two. A fresh Alexa read confirms `x feed the cats`, `start work`, and `warm up the car` all Disabled. The next cutover candidates are remaining lighting routines. Live HA readback also shows executions today for Guest Room Lights at 14:13, Good Morning at 06:23, Goodnight at 00:00, and Bed Prep at 15:21 Pacific. Ask about those observed invocations before duplicating them, especially the bedtime routines.

The owner said they did not invoke those four runs. Keep source unattributed. During the office acceptance check, “Siri, office lights” produced “On it.” One HA script and automation trace started at 15:24:30.397 Pacific, and the fan fixture, Jen desk light, and Booth Light each went from Off to On in 0.09–0.54 seconds from script start. The native Home scene timestamp remained unchanged. The voice path works, with spoken acknowledgment and ambiguous scene-versus-switch routing. Utterance-end timing was not measured. The Alexa voice relay `x office lights` is ready for reversible disable.

The owner accepted Bedside Lights, Kitchen Night Lights, and Gym Lights as already tested and working. This supplements the direct Apple Home and HA evidence above. No new voice timing or room attribution was claimed. The live Alexa list shows `x office lights` Disabled and the three corresponding relays still Enabled. `x bedside lights`, `x kitchen night lights`, and `x gym lights` are ready for reversible disable.

The owner confirmed all remaining `x` routines were tested and turned off. The live Alexa list verifies all 10 `x` routines Disabled. The enabled list now contains 9 entries, including the hidden no-op `Startseite`. The three morning/bedtime voice routines have verified HA core and Office HomePod behavior, with Alexa briefings and speech deferred. Network Check has a verified written result and its speech and phone delivery are deferred. The two Guard hooks and Abwesend still need an explicit choice on legacy away simulation and Away Goodnight. Groundhog Day is an audio-only legacy schedule with no verified replacement playback yet.

The owner disabled the three morning/bedtime Alexa routines. Live Alexa readback confirmed all three Disabled. At the owner's request, renamed the native Apple Home scene **Bed Prep** to **Get Ready for Bed** in place. HomeClaw readback confirmed the same scene ID and one power-On action against **HA Invoke Bed Prep** in House Controls. Test the new spoken phrase in normal bedtime use.

The owner confirmed Siri interpreted “get ready for bed” correctly. The 15:40:20 Pacific HA run completed the lighting and audio steps in about six seconds. Readback matched all 20 configured lighting and switch targets: 13 lights and the gym switch Off, dresser 20%, both bedside lamps 15%, cabinet On, sink and table lights 5%. The Bedroom HomePod reported playing at 10%, with “Gift Of Light” as the current track, and the Office HomePod was paused. The earlier 15:21 run hit a Music Assistant item-not-found error for the same Spa Radio library URI `library://radio/2`; the 15:40 run succeeded. Keep that intermittent playback failure open if it recurs.

The owner identified three missing Off targets after the run. Added the office ceiling fixture's light, the guest room wall lights, and the guest room craft desk switch to the existing Off actions in Get Ready for Bed. Readback confirmed config hash `47452629849b2c90` and all three new targets. A lights-only test turned all three Off at 15:48 Pacific, confirmed by fresh HA state. The next ordinary scene run will exercise the updated action list end to end.

The owner visually confirmed the three lights were Off. Their Alexa app shows five remaining enabled visible names: `groundhog day`, `verify connection`, `guard home actions`, `guard away actions`, and `modes`. The connector shows the first four plus `Startseite` and `Abwesend`, and has no entry named `modes`. Treat the app list as authoritative for owner instructions. The connector-only records were not proven to be user-editable routines or to correspond to `modes`. Inspect that app entry before charging any distinct behavior to it. Fresh HA config confirmed manual Arrive and Leave Home directly cover the Ecobee and Wyze global notification operations.

The owner chose manual Arrive Home and Leave Home as the only Home/Away controls. Simulated occupancy and automatically enabling Away Goodnight are deliberately retired behaviors. This clears `guard home actions` and `guard away actions` for reversible disable in the Alexa app. The separate visible `modes` entry still needs its trigger and actions checked.

The owner inspected Alexa's `modes` entry. Its Home and Away sub-routines are both empty, and the app offers **Remove Modes**. With the decision to use only manual HA-backed Home/Away controls, no required behavior remains in that app entry. It is eligible for owner removal after the Guard routines are disabled. The connector-only localization entries may be internal mode records, but the linkage is unverified.

At the owner's request, ran the Apple Home **Network Check** scene at 16:15:52 Pacific. One HA trace completed, the fresh internet probe reported reachable, the WAN link reported up, and HA created the written Connection Check notification at 16:15:56 Pacific. A fresh HomeKit read confirmed the switch reset to Off. Seven Music Assistant announcements were requested without a surfaced service error. Audible delivery still needs the owner's observation.

The owner heard nothing from the original Network Check announcement. An uncached direct HA `tts.speak` test to the same Office HomePod was audible. With the owner's approval for a whole-home test, direct TTS calls succeeded on eight targets: Bedroom, Closet, Guest Bath, Guest Room, Kitchen HomeView, Main Bath, Office, and the active Music Assistant Lounge endpoint `media_player.lounge_3`. Seven targets transitioned into Playing in the service results. Bedroom was already playing and later reported the original track and volume. The owner heard the whole-home test in the Office. That confirms Office audio and other-player telemetry, with room-by-room audibility and synchronous playback unverified. Laundry had no available HA playback endpoint for this test. The saved Network Check configuration was not changed.

The owner chose whole-house speech for Network Check. Replaced its failed Music Assistant announcement calls with direct HA `tts.speak`, using each available speaker's current volume. The current Lounge endpoint replaces the stale Lounge entry. Readback confirmed hash `1b50433f3a9533f7`. The saved Apple Home scene ran at 16:24:59 Pacific, eight speech branches ran, the written WAN/probe notification updated, and the bridged switch reset to Off. The owner heard the result. Google Translate is the only configured TTS engine, so the written result remains the fallback when cloud speech is unavailable.

Laundry contains a HomePod mini and a separate Echo, as confirmed by the owner. HA's `apple_tv` entry represents the HomePod. Its state was Unknown while the same HomePod's Music Assistant entry was Unavailable, both since about 07:20 Pacific. An eight-second AirPlay discovery from MIMOLETTE found other devices but no Laundry-named advertisement. This shows no available HA playback path at test time. It does not diagnose the speaker's physical power, Wi-Fi, or native Siri health.

The owner found the Laundry HomePod had lost its Wi-Fi connection and was still on 27.2.1. They restored Wi-Fi and started the 27.3 update. Both HA HomePod entries started reporting Idle again at 16:30 Pacific. The first playback request, made before recovery, did not produce a Playing state. Wait for the update before retesting.

The owner specified that HA needs no Alexa integration. Disabled the single HA Alexa Devices entry reversibly after checking saved config references. Readback showed `not_loaded` and `disabled_by: user`, and the Laundry Echo's former HA state endpoint was gone. The Office HomePod remained readable and TILSIT remained On. The Alexa connector still read the account and now reports only `verify connection` and `groundhog day` enabled. The newly verified Network Check clears `verify connection` for reversible disable. Groundhog Day remains a separate seasonal audio decision.

- **Feed Cats** completed once at 07:21:37 Pacific. Both feeder sensors reported one On-to-Off cycle. The saved Home scene timestamp stayed on December 17. The invocation route and owner observation are pending. Do not repeat a feeding for the sake of attribution.
- **Start Work** completed once at 10:20:34 Pacific, advancing the associated HA automation. The saved Home scene timestamp did not advance. Confirm whether the invocation was by Siri, HomeView, or another route.
- **Warm Car** completed once at 11:45:40 Pacific. Kia telemetry changed from climate Off to On at 11:46:12. The saved Home scene reports no execution timestamp. Confirm the invocation route and observed Kia behavior before treating the voice path as accepted. No new vehicle command was sent.

### Shared household announcements and temporary music grouping

Kitchen HomeView and Lounge started idle. A temporary Music Assistant join elected Kitchen as leader. Starting Spa Radio on Kitchen alone made both report Playing on the same track, “Night Light.” Stopped the sample and removed the join. Both returned to Idle with empty group membership. This verified shared playback by telemetry. Acoustic synchronization was not measured. The test replaced Kitchen’s idle queue with Spa Radio.

Created `script.household_announcement` (hash `07ca0b487871aae5`) with the nine guarded, parallel direct TTS targets from Network Check. Each available speaker uses its current volume. Network Check now calls the shared script after writing its result (hash `363e4b0b4b164b99`). Restored the original whole-home messages in Get Ready for Bed (hash `a3fae07b89c44ec3`), Goodnight (hash `edb7aa4544a8c9d2`), and Chanukah Sunset Reminder (hash `40ed3e2f7018c1a7`). Readback matched each existing action list plus the new last action. Bedtime announcements follow the existing audio request to preserve its start timing. Chanukah speech follows the existing calendar check and written reminder. End-to-end verification of those three announcements belongs in their normal use windows. Start Work’s previous spoken reminder targeted Office only. Keep the accepted Thursday Trash Reminder’s existing Intercom path to avoid duplicates.

Laundry was advertising AirPlay and both HA entries were idle. AirPlay still advertised software 27.2.1 at this check. A dedicated music test remains pending the update to 27.3.

Ran Network Check through the shared script once. The service response timed out after dispatch and the owner confirmed hearing the check. Room-by-room audible coverage and the Laundry post-update music test remain pending.

The owner reported that Office music sounded quieter after the shared Network Check. Office history showed native Apple Music Playing at 30% before speech, Music Assistant at 55% during speech, and Idle at 30% afterward. The reported volume setting returned to its prior value, but the recorded native Apple Music session did not resume in the test window. The speech path can temporarily change volume and take over a native playback session. Do not describe it as preserving playback or using each speaker's current volume.

Added native guard checks for Playing and Buffering to all nine targets in the shared script, in addition to Unavailable and Unknown. Readback verified hash `8bbd91143573ef1b` and all nine guards. Announcements continue in other available rooms. Because the bedtime routines request audio first, Bedroom may be skipped while that audio plays. No additional announcement was sent during this diagnosis.

### Apple Home music zones

The owner confirmed Siri's “everywhere” playback worked and asked to use Upstairs, Downstairs, and individual rooms. Apple Home already had both zones. HomeClaw's membership calls confirmed the expected indoor rooms were already assigned. Upstairs includes Bedroom, Closet, Dining Room, Kitchen, Living Room, Main Bath, and Office. Downstairs includes Basement, Guest Bath, Guest Room, Gym, Laundry Room, and Lounge. Outdoor rooms and House Controls were outside this membership check. No Apple Home changes were needed. Siri playback by zone remains to be heard during normal listening.

### Pandora retirement

The owner has paid SiriusXM and Apple Music subscriptions and is letting paid Pandora lapse. Live HA configuration searches for Pandora, `library://radio/`, and `play_media` found one active routine dependency: Get Ready for Bed uses `script.bedtime_audio` with the Spa preset and Pandora `library://radio/2`. Goodnight uses the same script with the independent pink-noise URL. The search covered HA automations, scripts, scenes and helpers. Personal Apple Shortcuts were outside that check. Music Assistant returned no live SiriusXM 1st Wave match. Planned replacement is SiriusXM Spa on Bedroom at 10%, with 1st Wave on Office for Start Work. Both need authenticated provider access and confirmed playable station IDs. Keep the existing bedtime source until a replacement plays successfully.

The owner connected SiriusXM. Music Assistant found `siriusxm://radio/firstwave` and `siriusxm://radio/spa73`. Each played a named track in a short Lounge test, and Lounge returned to Idle. The test replaced Lounge's idle queue. Office and Bedroom were already playing and were left alone. Switched the Spa preset to SiriusXM Spa (script hash `98ed1dde677920a7`), preserving the sleep preset and volumes. Added 1st Wave to Start Work after the existing actions (automation hash `a073b240f7ed94d9`), with playback failure isolated. Next normal runs will verify each intended speaker. Apple Music authorization is independent of these two routines. The owner reported a missing authentication popup and a developer-key field.

### December 18 session closeout

Bonjour AirPlay discovery verified the Laundry Room HomePod now advertises 27.3. No playback was started during closeout. Apple Music in Music Assistant 2.10.13 did not open its authorization window in Chrome or Safari on the direct LAN address. The owner deferred the documented Manual Music Token setup. The [closeout report](2026-12-18-migration-closeout.md) summarizes the accepted paths, pending tests, and remaining retirement gates.

### December 18 Luna recurrence at 19:26 Pacific

The owner heard a sharp click and saw the Luna abruptly jump to bright white. Before any corrective command, HA live diagnostics showed firmware Morph off (effect 0), all 35 pixels at 92–95% brightness and about 7% saturation at 3039 K, and Luna firmware 4.200. The tree's separate Kasa plug stayed On. Technicolor Christmas and both tree automations last ran at 15:13 Pacific. The Cleaning Lights script, which can request 100% when the tree plug is off, last ran at 16:28. Cleaning Done last ran at 16:35. HA recorded no Luna On/Off transition or matching logbook entry around the report. Recorder does not retain the color/effect attributes needed to reconstruct the transition. The recurrence puts the underlying failure back in open status despite the earlier 78-minute soak. A Luna-side power or firmware event, or a command outside the inspected HA paths, remains possible. No settings or device state were changed while collecting this evidence.

The owner localized the click to the Luna fixture itself, rather than its external power supply. This is a reported observation. The cause remains unconfirmed. Pause powered testing and advise unplugging the Luna if safe until LIFX assesses the abnormal noise and simultaneous change in output.

### Requested voice feedback

The owner restated the desired spoken content. Live reads found Get Ready for Bed and Goodnight call the shared household speaker script with fixed phrases. Get Ready for Bed says “Let's get ready for bed.” The missing wrap-up is a quick recap of the day, tomorrow's calendar, and tomorrow's forecast. Goodnight has “Goodnight, ding ding ding ding,” pending normal-use audibility. The shared script skips speakers that are already playing or buffering, including Bedroom when bedtime audio has started. Good Morning has an HA conversation-only AirNow AQI response. The Siri scene has no scripted audible briefing. The requested sequence is a fun fact or today in history, then calendar, reminders, and forecast, ending in a dad joke. Start Work starts 1st Wave and has no speech. Restore the fixed legacy comments in a sequence that follows the owner from Bedroom to Office, with the archived Alexa action order and wording in the baseline inventory above. The prior requirement for invocation feedback was to reply on the device that heard the request. Siri scene invocation does not give the current HA scripts a verified originating speaker. Preserve working functional actions while testing a voice path. No routines were run or changed for this review.

The owner approved household announcements for the two bedtime phrases and fixed Bedroom delivery for the rest of Goodnight. Updated Goodnight's household line to “Goodnight, ding ding ding.” Get Ready for Bed retains “Let's get ready for bed.” Both use the shared announcement guards. Added the two archived custom reminders to the sleep preset in `script.bedtime_audio` (hash `a0c5fe164eb777ae`), after stopping prior playback and before setting the pink-noise volume and starting it. The speech targets only the Bedroom HomePod. Bounded waits allow the speech to finish before noise starts. The Spa preset bypasses this step. Alexa's generated GoodNight response had no saved text. The saved HA Goodnight automation hash is `59cc971ef764ad45`. No routine was run for this edit. Confirm audibility, level, and sequencing at the next normal bedtime.

The owner asked Goodnight to take over Bedroom audio immediately. Moved the single shared Goodnight announcement into the sleep preset before pink noise. After the existing household stop/pause step, it sends an explicit idempotent Bedroom media stop and waits up to five seconds for playback to clear before calling the shared announcement. Bedroom can now hear the ding-ding-ding line before its two fixed reminders and before pink noise starts. Other rooms retain the shared script's playback guards. The Spa preset bypasses the Goodnight branch. Readback hashes are `d568676fafffd7d3` for Bedtime Audio and `8236d25851fb2be9` for Goodnight. No live playback was started for this edit.

### December 19 Luna unplugged and detached from routines

The owner unplugged the Luna and asked to remove it from all routines while keeping the tree plug in operation. Disabled Christmas Tree Accent Light Sync and removed the Luna-only conditional branches from Cleaning Lights and Cleaning Done. Readback verified both cleaning scripts retain all other actions, with hashes `c376003105d75e00` and `bbe013f327f1ebb5`. The Luna read Unavailable. The separate Kasa tree plug read On, and the Apple Home Christmas Tree scene still points to the existing Toggle Christmas Lights control. Its HA automation continues to target only the Kasa plug. The disabled sync and its separately runnable Technicolor Christmas script retain the previous configuration for later recovery. No plug or light was toggled during this check.
HomeClaw read all 29 saved Apple Home action sets, including the hidden sets, and found no direct Luna or Technicolor Christmas action. The four listed Apple Home automations likewise showed no named Luna action in their summaries or linked sets.

### December 19 migration resume check

A fresh Alexa read returned 29 routine records. Groundhog Day was the only Enabled routine. Verify Connection was no longer enabled. HA still reports its Alexa Devices integration disabled by the user and not loaded. TILSIT — LEAVE ON reads On from HA. The intended recovery device has yet to be checked, and no outlet command was sent.

Recorded December 18 playback provides destination evidence. Get Ready for Bed's 22:40 Pacific trace finished and Bedroom played SiriusXM Spa at 10%. Goodnight's 23:33 Pacific trace stopped Bedroom, issued household speech and the Bedroom-only reminders, and finished at 23:34:40. Bedroom then reported pink noise playing at 5%. The second speech call returned after the speaker had already gone idle and the subsequent four-second start wait timed out. This did not prevent pink noise. The traces and media history cannot prove who invoked the routines or what was audibly heard. Start Work had no run after its new music action was saved in the checked period. No routines were invoked during the resume check.

Remaining owner evidence can be batched in normal use: whether both Goodnight lines were audible on Bedroom, Start Work playback on Office, and TILSIT access from the intended recovery device. The Alexa-off trial, seasonal Groundhog Day source, and exact live Wyze IFTTT applets remain open.

### Home Assistant speech retirement

The owner asked to remove HA-generated speaker speech after it failed in household use. Removed the announcement calls from Get Ready for Bed, Chanukah Sunset Reminder, and Network Check, and removed the complete Goodnight speech branch from Bedtime Audio. Preserved Spa, pink noise, lighting, HVAC, the WAN and internet checks, and written notifications. Existing HA conversation text responses and native Apple Intercom are separate paths.

The retired Household Announcement script had one required message field, queued mode with a maximum of four, and one parallel action. Each branch skipped Unknown, Unavailable, Playing and Buffering and called `tts.speak` with `tts.google_translate_en_com`, using the message field and continuing on error. Its last config hash was `8bbd91143573ef1b`. Former targets were `media_player.bedroom_homepod`, `media_player.closet_homepod`, `media_player.guest_bath_homepod`, `media_player.guest_room_homepod`, `media_player.kitchen_homeview`, `media_player.laundry_room_homepod`, `media_player.lounge_3`, `media_player.main_bath_homepod`, `media_player.office_homepod`.

Readback hashes after speech removal are Bedtime Audio `98ed1dde677920a7`, Network Check `49fd6153cb51f733`, Get Ready for Bed `47452629849b2c90`, and Chanukah `a888bc346ab5e382`. Removed the idle shared script after a consumer search found no remaining HA calls and HomeClaw found no matching Apple Home accessory. Subsequent HA configuration searches found no hits for direct TTS, TTS media sources, Music Assistant announcements, or the removed script name. The 17:32 Pacific Apple Home Network Check ran once, the trace recorded the written WAN-up and probe-reachable result, and the bridged switch read Off after completion.

### December 19 Gym media export reconciliation

Live HomeClaw serial reads identify the unavailable Music Assistant duplicate `media_player.gym_apple_tv` on HASS Bridge 15 and the canonical `media_player.gym_gym_apple_tv` on the same bridge. The alternate's live characteristic read failed, and cached metadata supplied its serial. HA config search found no saved routine reference to the alternate. The canonical entity is the only target of Wake Gym TV through Apple TV. The current Multi bridge includes the media_player domain and has an empty exclusion list. A future one-entity exclusion should target the alternate only, after confirming direct HomeView and personal Shortcut use. No filter or pairing was changed.

At 17:34 Pacific, started one turn-on test with both canonical devices Off. The WebOS wake automation completed once (run `7fc50adfef7c06507d7ee69f872e731f`), and the canonical Apple TV reached Idle. The LG still reported Off after the observation window, and the alternate stayed Unavailable. Restored the Apple TV to Off and observed both canonical endpoints Off. This verifies the HA request reaches Apple TV. Physical LG wake or a delayed WebOS state update remains unverified and needs one observed test at the display.

### Gym follow-up with room vacant

The owner authorized Gym equipment testing. A Gym TV On command through its existing Apple Home accessory read back Active and woke the canonical Apple TV. HA initially kept the LG Off, then it became Unavailable. The HA error log identified the cause at 17:35:49 Pacific: WebOS authentication failed and requires accepting the pairing request on the TV. The Apple TV was returned to Off. The Yamaha soundbar stayed on its original Optical input at 20% throughout. Live LG characteristic reads failed after the authentication error, so physical TV standby could not be independently confirmed. No bridge, pairing, or soundbar setting was changed. Next test needs a person at the display to accept WebOS pairing and observe HDMI-CEC wake and standby.

### December 19 Groundhog Day and IFTTT readiness

Rechecked the actual replacement surfaces. No Groundhog Day HA configuration or Apple Home scene is saved. Two current Music Assistant track searches for “I Got You Babe,” including one qualified with Sonny and Cher, returned no playable catalog candidate. The Siri and Home replacement still needs a playable source for the specific recording. The legacy Alexa routine remains enabled, with the archived IFTTT virtual doorbell trigger and Bedroom playback.

A targeted Gmail search located the historical February 2025 Wyze outage notices and no current account inventory. The signed-in IFTTT list could not be checked in this session: browser access host unavailable and Safari had no accessible window. The separate Resideo IFTTT integration remains loaded, and its enabled relay still listens for the filtered IFTTT event and writes an HA notification. No retained traces were returned. Keep that relay and native vendor alerts in place. An account-side applet list is still needed to identify the live Wyze triggers and actions before replacing or retiring them.

### Laundry HomePod post-update playback

Both Laundry HomePod entities were Idle at 20%. Started SiriusXM Spa on the Music Assistant entity. Both the Music Assistant and native Apple TV integration entities reported Playing and the same track title, “Lotus.” Stopped only the sample. Both returned to Idle at 20%, with no speaker group active. The sample replaced the idle Music Assistant queue. This verifies post-update playback by device telemetry. No listener was present for audible confirmation.

### Scheduled behavior with HA Alexa Devices disabled

December 19 live trace and recorder checks used normal runs only. Morning Speaker Volume triggered at 03:15 Pacific, completed both guarded volume calls, and Bedroom moved from 5% to 30%. Kitchen HomeView was already at 30%. The HA Chanukah sunset trace ran the calendar query at 15:59 and stopped at its false date guard, as intended outside the holiday.

HomeClaw confirmed the four native Home lighting schedules are enabled. HA recorder shows both porch lights turned On at 06:49:35 and Off at 08:49:37, consistent with the sunrise-minus-45-minute automation and two-hour duration. Front Porch Light 2 and the kitchen table light both turned On at 15:14:36, consistent with their sunset-minus-45-minute schedules. The table light recorded another On update at 15:59:35, consistent with its separate sunset schedule. Native action sets provide no last-run timestamps, so the lighting attribution rests on matching enabled schedules and device transitions. These are representative background results, not a complete Alexa-off acceptance trial. No actuators or schedules were changed for this check.

### Alexa retirement inventory and independent alarms

A fresh read returned 29 routine records, with Groundhog Day still the only enabled routine, plus 94 smart-home entries, 28 room groups, and 16 online device records. By device family the last set includes nine Echo registrations, five whole-home audio registrations, one Gym Soundbar record of unknown family, and one This Device record. The retired Atomi endpoints, LiveKey garage actions, old iRobot devices, and all three mkZense virtual triggers are still visible in the smart-home inventory. These are account inventory results, not proof which skills are enabled or which devices remain in use.

Alexa's separate notifications list returned 26 records. Two enabled alarms belong to Bedroom CRU, at 05:39 and 05:51 with weekday recurrence and next recorded date December 21, 2026. There is also one enabled undated task, “Shave,” with no match in the device list. Treat the two alarms as potential household dependencies until the owner confirms they may lapse or verifies replacements. The routine inventory alone would miss them. No account records were changed. Add the alarm decision to the batched owner acceptance before disconnecting the Bedroom Echo.

The direct ROMANO Home Assistant web address answered HTTP 200 from this workspace. HA read the emergency outlet On with cloud connectivity, and current HomeKit bridge filter readback found no TILSIT outlet export. No power command was sent. The owner still needs to open the direct route from the intended recovery device. Consolidated the outstanding acceptance items and trial sequence in the migration handoff.

### December 19 Shortcut inventory follow-up

The Mac CLI returned 23 synced Shortcut names. The feeding entry is now named Feed the Cats Shortcut, distinct from the saved Feed The Cats Apple Home scene. The scene still consists of one On action against Trigger Cat Feeders. Two December 19 HA feeding script traces finished at 10:44 and 14:37 Pacific, with no corresponding new Home scene timestamp. The route for those runs is ambiguous. The Mac native Shortcuts window was unavailable for action inspection. Kept the feeding Shortcut pending consumer review and preserved the separate Trash Alert, Take out the trash, What is the time, and Cat Boxes entries. No routine was run. Sent one batched request for emergency-device reachability, Bedroom Echo alarm disposition, and active Wyze applets before the reversible trial.

Kitchen HomeView prerequisite recheck: live Apple Home readback confirmed Start Work, Office Lights, Guest Room Lights, Gym Lights, and Closet each retain one On action on their dedicated bridged switch. This verifies saved wiring but cannot establish which tiles the physical HomeView presents. The latest Start Work trace still ends at action 4 from before SiriusXM was added as action 5. No additional run was started while awaiting normal-use acceptance.

Groundhog Day catalog selection is now exact. Apple Music US resolves Sonny & Cher's [“I Got You Babe”](https://music.apple.com/us/album/i-got-you-babe/40288222?i=40288233) from The Beat Goes On, track ID `40288233`, ISRC `USAT27500019`, dated 1965 and 3:14 long. The catalog includes several other recordings with the same title. Select this recording in the iPhone or iPad Home media editor for the Bedroom at 10%. Catalog availability does not prove HomePod playback. Verify the scene on the Bedroom HomePod before adding the February 2, 6:00 a.m. Pacific schedule or retiring the Alexa path.

### Owner-dependent trial gate

After repeated checks, the reversible Alexa-off trial is waiting for the intended recovery-device access check and disposition of the existing Bedroom Echo alarms. The live Wyze applets still require the signed-in account view. Groundhog Day still has no saved HA replacement and remains the only enabled Alexa routine on fresh readback. The active worktree handoff lists the remaining HomeView, Gym pairing, and seasonal playback checks. No Alexa or emergency outlet state changed during this audit.

The owner confirmed TILSIT is accessible from the intended recovery device and confirmed both Bedroom Echo weekday alarms are still required. Replace and accept both alarms before including the Bedroom Echo in the off trial. The owner deferred the Wyze IFTTT account review. The owner is at the Gym and can observe or accept TV pairing.

Gym reauthorization passed. The owner accepted the pairing prompt on the LG. At 17:57:37 Pacific, the existing WebOS integration changed Gym TV from Unavailable to On and reported HDMI1. The integration is loaded with no pending reauthentication flow. A fresh Apple Home read succeeded on all 14 readable characteristics. No power, input, or volume command was sent for this verification. Cold wake and standby through the restored path are separate from this pairing readback.

The owner authorized one observed Gym TV cycle. Apple Home verified Off and then On on the existing Gym TV control. HA initially saw both the LG and Apple TV Off, then one Gym wake trace finished (`457e2ee116ac8746d9a375fa31931758`) and the canonical Apple TV became Idle. The owner confirmed the LG screen went off and came back on, verifying physical wake and standby. HA's WebOS state stayed Off even after a targeted Gym entry reload. The entry remained loaded without a pending reauth flow, and there was no new Gym TV authentication error in the inspected log. Treat remote WebOS power readback after HDMI-CEC wake as unresolved. Keep the known working control path and avoid automations that infer physical power from the stale state. No bridge change was made. The inspected HomeClaw connector and CLI expose no HomePod alarm creation command.

The owner also confirmed the Apple TV physically cycled along with the LG. Later HA readback caught up: Gym TV reported On on HDMI1 from 18:00:13 Pacific, about 64 seconds after the wake automation started. The Apple TV reported Idle. This closes the observed off/on test with delayed LG state convergence. The targeted WebOS reload happened before convergence, so the test does not establish how long the LG would take to update without a reload.

The latest Office preflight reported occupancy On and the Office HomePod actively playing native audio, so no Start Work test was sent. Updated the current handoff to reflect verified TILSIT access, required Bedroom alarm replacements, and completed Gym physical power acceptance with delayed LG telemetry.

The owner confirmed the Office was physically vacant, but consecutive live preflights still showed ongoing AirPlay on the Office HomePod. The native session cannot reliably be restored if replaced, and approval to interrupt was requested and remains unanswered. The latest Start Work trace still predates its 1st Wave action. The goal again waits for external input or state changes: the HomePod stream must stop or be cleared for testing, the two required Bedroom alarm replacements must be accepted, and the owner deferred the IFTTT inventory. No scene or actuator command was sent in these preflights.

The owner explicitly authorized replacing Office AirPlay. At 18:06:31 Pacific, ran the saved Start Work scene once. Its HA trace `360fd8d64ebb9a0de504678f825e1915` finished through the playback action. The Office HomePod reported SiriusXM 1st Wave playing “SAFETY DANCE” at 30%. Jen's desk reached 80% at 4000 K, the ceiling light turned On, and the fan reached 16%. Stopped the sample and restored both lights and the fan to Off. The HomePod returned to Idle at its original 30%, unmuted. The interrupted AirPlay session was not restarted. This verifies destination playback by telemetry from the real saved scene. The physical Kitchen HomeView display remains outside this test.

The owner reported setting both required weekday alarms on the Bedroom HomePod. Setup is owner-confirmed. Audible delivery at the intended 05:39 and 05:51 weekday times still needs normal-use acceptance. Keep the original Echo alarms available through that check. No alarm settings were changed remotely.

The owner used one-time alarms on the Bedroom HomePod in normal morning use, plans to use them again tomorrow, and explicitly accepted the HomePod alarm workflow. This supersedes the earlier requirement to prove both repeating weekday schedules. The Bedroom alarm acceptance gate is satisfied. Keep the Echo alarm records available for rollback until the reversible Alexa-off trial and permanent retirement decision. No Alexa alarm settings or hardware state were changed.

The owner turned off the Alexa alarms. Fresh Alexa readback showed both Bedroom weekday records (05:39 and 05:51) Off and zero enabled alarms. Groundhog Day was still the only enabled Alexa routine, and HA still read TILSIT On. The first reversible trial can start with the Office Echo alone while keeping its registration. Leave the Bedroom Echo and IFTTT paths available for the outstanding seasonal and camera checks. Observe normal-use Office Siri lighting and Start Work with the Office Echo unplugged. Reconnect that Echo if a required behavior fails. Physical disconnection has not occurred as part of this check.

The owner unplugged the Bedroom Echo first. Start the reversible trial with Bedroom based on that physical observation. The immediate Alexa inventory still listed Bedroom online, so that account flag did not independently confirm disconnection. HA still read the Bedroom HomePod Playing and TILSIT On. Leave the Echo registered for rollback. The seasonal Groundhog Day routine remains configured in Alexa but cannot play through the unplugged Bedroom Echo. Test the HomePod alarm and retained Bedroom routines in normal use, and keep the pending seasonal replacement explicit.

The owner explicitly deferred Groundhog Day. A replacement before February 2 is optional, and omitting the routine is acceptable if no reliable playback path is available. Remove it from the core acceptance and reversible Alexa-off trial gates. Keep the saved Alexa registration during the reversible trial. The Bedroom Echo can remain unplugged while normal Bedroom checks proceed.
