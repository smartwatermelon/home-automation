# December 16 routine migration plan

Build and verify **Cleaning Done**, then **Good Morning**, **Get Ready for Bed**, and **Goodnight**. Reconcile the existing **Cleaning Lights** scene while preparing Cleaning Done. Finish the light, climate, and existing media-stop behavior before starting the separate music and custom speech work.

Use the Start Work pattern for household controls. A native Apple Home scene turns on a bridged momentary switch, which invokes a Home Assistant script. Reuse existing switches and scripts where their mappings are verified. Use Home Assistant or Apple Home state as acceptance evidence. Test from HomeView and use a short native Siri phrase where someone is available to try it. Keep the Alexa routines available through household cutover.

## 1. Cleaning Lights and Cleaning Done

- Inspect the existing Cleaning Lights scene against its Alexa counterpart. Record the room-by-room targets and values. Account for the retired bedroom fan bulbs and relocated Andrew Desk bulb. Identify what the Hydra outlet powers before deciding whether it belongs in a lighting scene.
- Write down the intended post-cleaning power, brightness, and supported color temperature for each affected room. Cleaning Done should apply those fixed defaults, including when it runs twice.
- Use a positive vacancy reading before resetting office lights. Leave the office alone when it is occupied or the sensor is unavailable, unless the household wants different behavior. Confirm the defaults and occupancy rule together before wiring the scene.
- Test the two native scenes in sequence. Verify the cleaning levels and the fixed defaults. Check both office branches using real occupancy state or a test fixture that exercises the same logic. Restore any temporary test state.

## 2. Good Morning

- Read the existing Home Assistant script, any automation it calls, the Apple Home scene, and the Alexa routine. Reuse the working entry point and verify which lights and climate settings it actually changes.
- Implement or complete the ramp for the agreed lights. Preserve lights already at or above the target. Apply the agreed morning climate mode and setpoints.
- Test a light that starts off or below target and one that starts above it. Verify the final light levels and climate state through readback, then restore the test settings. Add breakfast or briefing audio in the later speech work if desired.

## 3. Get Ready for Bed and Goodnight

- Trace both existing HA scripts and both Apple Home paths. Compare them with Alexa **Get Ready for Bed** and **Goodnight Announced**. Keep the pre-bed setup and final sleep routine distinct where their intended actions differ.
- For Get Ready for Bed, verify the media-stop targets and the intended lighting changes. Use readback to confirm the selected players stop and the lights reach their targets.
- For Goodnight, verify the intended lights, climate, and existing playback-stop targets. If an existing sleep timer is part of the implementation, check that it cannot stop playback started later. Add new sleep audio and its timer together in the music phase.
- Verify each saved scene independently and record the invoked script, target states, and any devices that could not be tested.

## After these routines

1. **Music providers and playback.** Inventory authorized access for SiriusXM, Apple Music, YouTube Music, Pandora, and any other sources you want. Confirm what each provider can play and test representative content on the intended player or group. Start with **SiriusXM 1st Wave** for Start Work. Then wire the agreed sources into morning, bedtime, and sleep playback.
2. **Optional custom voice responses.** Use the confirmed HomePod and Shortcuts findings as the baseline. Test any candidate on the device that heard the command, including a HomePod, and verify it repeatedly before making it part of the household experience. Keep routine control usable through native Home scenes while evaluating speech.

Update the [migration backlog](alexa-migration-backlog.md) with each scene’s confirmed behavior, exact readback, and any deferred action.
