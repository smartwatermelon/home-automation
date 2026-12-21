# Start Work pilot inventory

December 15, 2026 · Local working record. Review before publishing household details.

PR #1 merged as `293832bf5112b58b0c0f3152ac703a8dbbaf249b`.

## Verified paths and capabilities

- Alexa still has an enabled Start Work voice routine. Its two light batches each request power on, 80% brightness, and Alexa's daylight-white preset. The routine also contains sound, speech, waits, a custom command, and an announcement. Its two light targets and custom command still need mapping before claiming parity.
- HA's enabled `automation.start_work` responds to the conversation phrase and currently requests 80% brightness and 5000 K for `light.office_office_jen_desk` only. The light advertises 2202–4000 K. The current supply of 5000 K exceeds that range.
- HA's `script.start_work` calls the automation and can serve as the existing entry point after confirming its Apple Home exposure and any Shortcut dependencies. A similarly named virtual button also exists. Its relation to the legacy route remains unverified.
- HA reports discrete speed control for `fan.office_ceiling_fan_main_fan`; it was on at the first speed step during the read.
- The office ceiling light exposes power only. Previous testing confirmed the reversible HA and HomeKit power paths.
- Apple Home lists Office Lights with one action and Metric Office with zero exposed actions. The scene list provides counts. Identify actual scene targets and inspect native Home automations and Siri Shortcuts before changing bridge membership or identities.

## Acceptance for the first pilot

1. Confirm the intended lights, brightness, white setting and fan speed. Compare Alexa targets to the HA and Apple Home controls and use only each light's supported values.
2. Use an existing entry point where it fits. Preserve the current Alexa path and all Apple Home accessory identities while testing the replacement.
3. Invoke the pilot from Siri, confirm the intended lights and fan physically respond, and verify HA and Apple Home readback. Agree on a starting-state restoration plan for testing.
4. Add speech and music after control acceptance. Verify that speech comes from the device that heard the request and that music starts on the intended player.
5. Before any bridge cutover, verify native scene, automation and Shortcut dependencies for every accessory affected.

This pass read live configuration and inventory. It did not run Start Work or change any automation, scene, bridge, Shortcut or device.

## Resumed connection and target checks

Representative read calls succeeded from this Codex session through Alexa MCP ROMANO, HA-MCP ROMANO and HomeKitMCP ROMANO.

| Alexa target | Home Assistant | Apple Home |
| --- | --- | --- |
| Office Andrew Desk | `light.office_office_andrew_desk`, IKEA TRÅDFRI. Registered for 2202–4000 K, currently unavailable and assigned to “Not in use right now.” | Office Andrew Desk exists in Office and reports reachable, but the state response contained no properties. Physical availability is unverified. |
| Office Jen Desk | `light.office_office_jen_desk`, IKEA TRÅDFRI. Available, with a 2202–4000 K range. | Office Jen Desk exists in Office and reports reachable. |

Both Alexa light actions request 80% and daylight white. The custom command plays SiriusXM 1st Wave on Office. The similarly named HA button belongs to the Alexa Devices integration. Apple Home exposes a Start Work switch under House Controls. No invocation was needed to find it. The speaker-group membership, native scene and Shortcut dependencies, and end-to-end Siri invocation remain to be verified.

The owner confirmed Andrew’s desk bulb was moved and is currently out of use. Exclude it from the pilot. The available Jen Desk light can provide a capability test within its advertised range. Preserve the existing Apple Home switch identity when testing the entry point.

### Native Home and Shortcuts inspection

- In Apple Home, **Office Lights** targets the **Office Desk Lights Toggle** switch under House Controls. **Metric Office** targets playback on the Office HomePod. The HomeKit connector reported zero exposed actions for Metric Office, so native Home inspection was needed to see the media dependency.
- The Mac Home app showed four native automations. The evening indoor-light automation listed bedroom, kitchen and living-room targets in the visible detail. The remaining rows were named for front lights, the front porch and the kitchen table. This was a targeted review, and the full accessory membership of every automation and scene remains unverified.
- The Mac Shortcuts library returned no shortcut named Start Work. All six personal automations visible on this Mac were disabled. Other names, indirect Shortcut references and device-local libraries on iPhone or iPad remain unverified.
- HA's separately named `automation.office_lights` toggles Jen's desk light and then toggles the Office area that contains it. Jen's lamp can therefore be targeted twice. The exact association between that automation and the Home scene's toggle was not established. Keep it distinct from the Start Work pilot until the origin of the Home toggle is confirmed.

The live HA HomeKit Script bridge has a stored accessory assignment for `script.office_lights`. That script calls `automation.office_lights`, which targets Jen's desk light both directly and through the Office area. This verifies the HA side of the bridge path. The Apple Home display-name match to **Office Desk Lights Toggle** remains an inference until the accessory identity is matched or the scene is exercised in a coordinated test.

The pilot has one desk light in scope, Jen’s. Choose a setting within its supported color range and confirm the invoking device and output for Siri and music. A bridge cutover separately requires verifying all native dependencies for the accessories it would affect.

## Siri pilot result

Updated the existing Home Assistant Start Work automation from 5000 K to 4000 K and kept the 80% brightness target. The first Siri command reached the script and automation and reduced the already-on lamp to 80%. For a visible repeat, turned Jen's lamp off first. The owner invoked Start Work again and saw it switch on after Siri said “one sec... still working...” Home Assistant reported the light on at 204/255 brightness and 4000 K. Apple Home reported power on and 80% brightness.

The second pilot increment added the office ceiling fan at its first speed step. Started the test with the fan off. The owner invoked Start Work through Siri and confirmed the fan started. Home Assistant recorded the automation run, the fan on at 16%, and Jen’s lamp at 80% brightness and 4000 K.

Created the personal Siri Shortcut **Start My Workday**. It turns on the existing Apple Home Start Work switch and uses Speak Text to say “Work mode is on.” The owner confirmed the phrase played on the Apple Watch when invoked there and on the iPhone when invoked there. Office HomePod speech routing is still to be tested.

The owner renamed the personal shortcut to **opera**. The iPhone spoke its reply, the rename synced to the Mac with both original actions present, and the Watch displayed the renamed shortcut after a sync delay. HomePod voice invocation remains unresolved. Native Home settings show Automatic Recognition and Personal Content on for the owner, with Personal Content dependent on the paired iPhone being nearby. The Mac view does not expose the per-HomePod setting.

The owner confirmed Personal Content is enabled on all devices. With the iPhone nearby, the Office HomePod identified the owner by voice but did not resolve **opera** as a personal shortcut. Created **Purple Acorn**, containing a single Speak Text action and no Home actions. The Office HomePod also failed to launch it by name, with an explicit shortcut request, and in the follow-up prompt for a shortcut name. Confirm the diagnostic shortcut syncs and runs on the iPhone before using it to compare another HomePod. The Office HomePod has not demonstrated spoken feedback through personal shortcuts.

The owner reported that the Office HomePod runs **What is the time** and speaks its custom time-and-cat-feeding line. Native Shortcuts inspection confirmed that this workflow gets and formats the current date, then uses the same Speak Text action as **opera** and **Purple Acorn**. General HomePod personal shortcut execution and local speech therefore work in this setup. The failure is limited to resolving or launching the tested new shortcuts so far. A HomePod shortcut-discovery or sync difference remains a hypothesis.

The Office HomePod also ran the existing **What is the time** shortcut when asked explicitly. After the owner applied HomePod OS 27.3 and the device restarted, the owner confirmed that both **Purple Acorn** and **opera** worked from the Office HomePod. The combined update and restart cleared the observed failure. The test cannot distinguish which part resolved it.

Later tests placed the Lounge and Office HomePods in the same office within a few feet of the same iPhone. After the Lounge HomePod was factory reset and re-added, it still failed to resolve personal shortcuts. The previously working Office HomePod subsequently failed too. The earlier Office HomePod success is a point-in-time result, and personal Shortcuts have not demonstrated repeatability for this routine.

Use the existing Apple Home Start Work switch and HA script as the candidate primary entry point. Validate direct native Siri control from both HomePods and the HomeView control separately. A native Home automation or scene can use the same switch where needed. Custom speech from the device that heard the request is a separate capability and remains unresolved on this path.

The Lounge HomePod successfully ran the native Siri command “Turn on Start Work.” Home Assistant recorded the script and automation at 2:26:09 PM Pacific, with the fan on at its lowest speed and Jen's lamp on at 80% and 4000 K. HomeView remains a separate invocation test.

The owner then invoked Start Work in HomeView, and HA showed a second run separate from the Lounge Siri invocation. The agreed design uses a native Apple Home scene to set the bridged Start Work switch to On. That switch invokes `script.start_work`, which triggers the Home Assistant Start Work automation. The switch is the existing momentary control. The Home scene is the proposed presentation layer. The separate native Home scene still needs an end-to-end test once created.

## Native Home scenes as the household interface

The owner chose native Apple Home scenes for migrated Alexa routines. A scene sets a bridged momentary switch to On, and the switch invokes a Home Assistant script. The script can call an existing Home Assistant automation when that preserves its other triggers. Siri and HomeView are the household entry points. Custom spoken responses are optional.

The existing **Closet** scene is the first household verification. It has one Home action, and Apple Home lists **Closet Fan Lights Toggle** in House Controls. The HA **Closet Lights** script calls the **Closet lights** automation, which toggles the two closet bulbs. Two direct Apple Home scene runs triggered that HA automation and verified both bulbs turning on, then returning to their original off state. Still verify the exact spoken phrase “Siri, closet” with the household member who will use it.

Before removing an extra Home tile, check whether a native scene or automation uses its accessory. Keep the bridged switch behind any retained scene. Test any proposed visibility change in HomeView separately.

The owner confirmed that “Siri, closet” worked for him. He noted that better HomePod placement may improve pickup. His wife was unavailable to test the command. Treat her in-room test as a household acceptance check while other scene work proceeds.

## Start Work scene build

The native scene editor opened, but the Mac window connection dropped while selecting the accessory. A fresh Apple Home scene listing confirmed that **Start Work** had not been saved. The HomeKit connector currently exposes list and execute operations for scenes. Complete creation in the Home app with the existing **Start Work** switch in House Controls set to On.

For the separate music step, the live Home Assistant Music Assistant integration is loaded and an Office HomePod player is visible and idle. The SiriusXM station and intended playback group still need verification before connecting playback to the routine.

A live Music Assistant global radio search for **1st Wave** returned no matches. Music Assistant supports a [SiriusXM provider](https://www.music-assistant.io/music-providers/siriusxm/) with a paid subscription. The catalog search does not establish whether the provider is configured, authorized, or filtering stations for the active account.

The owner saved the native **Start Work** scene with one action, turning the bridged Start Work switch on. Executing the saved scene through HomeKit MCP triggered the HA script and automation at 6:57:48 PM Pacific. Jen’s desk lamp and the office fan both started from off. HA then reported the lamp on at 80% and 4000 K and the fan on at its first speed step, 16%. The native scene is the verified light-and-fan entry point. SiriusXM playback remains a separate item.

December 18 playback review: the live Start Work automation unmutes the Office HomePod and sets it to 30% after the light and fan actions. It has no playback action. Music Assistant search resolved the working Get Ready for Bed station Spa Radio to `library://radio/2` but returned no radio entry for SiriusXM 1st Wave. Reuse the direct `music_assistant.play_media` action with the verified station URI and Office HomePod once the station is available. Keep playback optional so the lighting and fan run even if the music provider fails.
