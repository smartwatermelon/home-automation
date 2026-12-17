# December 17 Alexa routine migration

Today's build order is **Cleaning Lights and Cleaning Done**, **Good Morning**, **Get Ready for Bed**, and **Goodnight**. Use **Start Work** as the working reference. The live Alexa inventory still shows 36 routines, 26 enabled. HomeClaw lists Start Work with one action, Cleaning Lights with 51, and Good Morning with zero. It lists no Cleaning Done, Get Ready for Bed, or Goodnight scene under those names. Confirm scene details, existing HA scripts, and any alternative names before making changes.

## One native entry point per voice routine

Use a native Apple Home scene with a short, distinct household name. Its single action sets a HomeKit-bridged momentary **switch** to On. Reuse the Start Work pattern and label new switches with names such as `HA Invoke Cleaning Done` in the existing House Controls room. Turning the switch on invokes the HA script or automation, and the control returns to Off so the scene can run again. Verify that reset and a second activation. Keep routine logic in HA and preserve any other callers of reused scripts. For background routines, use a suitable HA or native Home schedule or event instead of requiring a voice scene.

Use HomeClaw ROMANO first for HomeKit work. Its registered scene tool supports list, get, and trigger. Direct scene creation and editing are available through the installed HomeClaw CLI. Verify connector capabilities at execution time, report the gap and any fallback, and read back saved scenes through HomeClaw ROMANO. Keep the original MCP running.

## Execution order

| Routine | Build and acceptance |
| --- | --- |
| **Cleaning Lights / Cleaning Done** | Compare the 51 existing actions with Alexa and the current indoor light inventory. Reconcile retired bulbs and the relocated desk bulb. Resolve what Hydra powers before changing its action. Gather any missing room-by-room post-cleaning defaults in one question while independent work continues. Cleaning Done should apply fixed power and brightness defaults, plus supported color temperature where specified. Reset office lighting only with confirmed vacancy. Check both occupancy branches, repeat the scene to prove the defaults are stable, and restore temporary test states. Move Cleaning Lights into the HA pattern once its action list and dependencies are verified, preserving the existing scene identity where feasible. |
| **Good Morning** | Inspect the zero-action Home scene and the existing HA path. Reuse the scene if appropriate. Verify the agreed light ramp and morning climate settings. Test a light below target and one already above target. Verify that the latter is preserved. |
| **Get Ready for Bed** | Compare the existing HA script with Alexa and verify the lighting and existing media-stop targets. Consider **Bed Prep** as the two-word native scene name and test the spoken phrase for collisions. |
| **Goodnight** | Use the enabled **Goodnight Announced** routine as the reference and keep its behavior distinct from Bed Prep. Verify the intended lights, climate, and existing playback-stop behavior. Check any existing timer for interference with later playback. |

## Verify and close out

- For each routine, record the Alexa actions in scope, the saved Home scene and its switch action, the switch returning to Off, the HA trace or execution timestamps, and final device readback. Test repeat invocation. A matching starting state alone does not establish that a routine ran.
- Group household Siri from HomePod and HomeView checks into one short session. Record each separately from connector execution. Ask the owner only for physical checks or behavior decisions that cannot be verified independently.
- Keep Alexa and existing shortcut paths available through acceptance. Keep native scenes independent of personal Shortcuts. Leave announcements, briefings, new music, and sleep audio for later. Preserve access to the emergency reset outlet and leave its power state alone.
- Update the migration backlog and classify every enabled routine as verified, today's build, deferred, or needing a decision. Use the backlog for the second batch after today's four work items. Keep live details local under the repository data policy.

## Goal Mode prompt

```text
/goal Execute docs/2026-12-17-routine-migration-plan.md in the home-automation workspace. Finish and verify the light, climate, and existing media-stop behavior for Cleaning Lights/Cleaning Done, Good Morning, Get Ready for Bed, and Goodnight. Use Start Work as the reference. Continue independent work when a household decision or physical check is pending.

Compare each live Alexa routine with HA and Apple Home before editing. Reuse verified scripts and switches. For voice entry points, use short native Apple Home scene names. Each scene sets a machine-named bridged momentary switch in House Controls to On, which runs the HA script or automation and returns to Off. Keep personal Shortcuts out of the new paths. Defer Siri announcements, briefings, and new music or sleep audio.

Use HomeClaw ROMANO first for Apple Home. Report any operation it cannot perform or verify and identify the fallback. If direct scene creation or editing is still missing from MCP, use the installed HomeClaw CLI where available and read the result back through HomeClaw ROMANO. Leave the original HomeKit MCP, Alexa routines, and existing shortcuts in service. Preserve existing scene and accessory identities where possible, and leave the emergency reset outlet accessible and untouched.

Batch questions about cleaning defaults, Hydra, climate, or other household behavior only where the answer changes the implementation. Verify each saved scene action, switch reset, HA execution, device states, and repeat invocation. Restore temporary test states. Batch the Siri/HomePod and HomeView checks with me and record them separately from connector testing. Update the local migration backlog with exact acceptance results and outstanding items. Keep private details local. Continue until every in-scope item is verified or has a specific blocker that requires my input.
```
