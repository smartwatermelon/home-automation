# Alexa migration session closeout

December 18, 2026 · Private household working record

Most daily routines now run through Siri, Apple Home, and Home Assistant. The HA Alexa Devices integration is disabled. Full Alexa retirement remains open pending a reversible Alexa-off trial and the remaining dependencies below.

## Accepted and verified

| Area | Result |
| --- | --- |
| Daily controls | The owner accepted Siri Feed the Cats, Start Work, Warm Up the Car, Office Lights, Bedside Lights, Kitchen Nightlights, and Gym Lights. The migrated Alexa relay routines and their tested equivalents were disabled. Cleaning Done passed with the office naturally vacant. |
| Bedtime | Siri understood Get Ready for Bed after the scene rename. Added the office ceiling, guest room wall lights, and craft desk to its Off actions. The owner confirmed those lights went off in the direct test. |
| Christmas Tree | The LIFX Luna runs a 40% jewel-tone palette with firmware Morph. The owner approved brightness and color motion. Per-pixel diagnostics verified the lit zones during a soak exceeding 78 minutes, even when HA's scalar brightness read zero. The tree plug and Luna passed a repeat after the corresponding Alexa routine was disabled. |
| Home and Away | Manual Arrive Home and Leave Home are the only retained controls. Ecobee and Wyze notification actions passed. Simulated occupancy and automatic Away Goodnight were retired by owner decision. |
| Network Check | The owner heard the saved scene in Office. HA verified the WAN and internet probe notification and the switch reset. Other speakers showed playback activity. Audible coverage room by room is pending. |
| Music groups | The owner verified Siri playback everywhere. Apple Home already had Upstairs and Downstairs with the expected indoor room membership. A temporary Kitchen HomeView and Lounge group played the same track on both by telemetry. Both returned to idle and ungrouped. Siri floor playback and acoustic sync were outside the verified results. |
| Music actions | SiriusXM 1st Wave and Spa both played on Lounge. Start Work now requests 1st Wave on Office at 30%. Get Ready for Bed now requests Spa on Bedroom at 10%, replacing the identified Pandora routine dependency. Goodnight retains its pink-noise source. |
| Laundry | The owner restored Wi-Fi. AirPlay discovery confirmed the HomePod now advertises 27.3. Post-update playback is pending. |

## Announcements and audio follow-up

The shared announcement script serves Network Check, Get Ready for Bed, Goodnight, and Chanukah Sunset Reminder. During the Network Check test it interrupted native Apple Music in Office. The reported volume went from 30% to 55% during speech and back to 30%, but the prior Apple Music session did not resume in the recorded window. The saved fix skips playing, buffering, unknown, and unavailable speakers. Readback verified all nine guards. Test this in normal use. The Bedroom may be skipped if bedtime music is already playing.

Music Assistant 2.10.13 did not open Apple Music authorization in either browser on its direct LAN address. The owner deferred the documented manual token setup. This is independent of the two SiriusXM routines. Phone delivery is desired and deferred.

## Remaining migration gates

1. In the next normal uses, confirm 1st Wave in Office, Spa in Bedroom, the bedtime announcements, and Siri floor playback. Test Laundry playback after the update. Check Kitchen HomeView and TILSIT emergency access from the intended recovery device. Keep TILSIT On throughout.
2. At the last Alexa connector read, Verify Connection and Groundhog Day were enabled. Verify Connection is ready for reversible disable in the Alexa app. Keep Groundhog Day available until the February 2 playback replacement is verified or the owner chooses to defer it explicitly.
3. Identify the still-active Wyze IFTTT applets and verify their replacements before removing them. Continue device and bridge reconciliation using saved scene, HomeView, and Shortcut dependencies. Keep the original HomeKit MCP available.
4. Complete representative voice, scheduled, event, and emergency checks with Alexa reversibly unavailable before permanently retiring registrations, skills, Echo hardware, or fallback paths.

The [progress ledger](2026-12-17-migration-progress.md) holds the evidence and configuration hashes. The [handoff](2026-12-17-migration-handoff.md) is the starting point for the next session.

## Late Luna recurrence

At 19:26 Pacific, the owner heard a loud click and saw the Luna jump to bright white. Live diagnostics confirmed Morph was off, with all pixels at 92–95% and low saturation. The Kasa tree plug remained On and the inspected HA routines had no run at that time. The delayed failure is open again. See the [recurrence evidence](2026-12-17-migration-progress.md#december-18-luna-recurrence-at-1926-pacific).
