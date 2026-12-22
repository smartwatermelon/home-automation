# Milestone 2.1 — Validate and dispatch one command

**Proposed goal** · Starting from the [working echo](milestone-2.md), dispatch a single approved command on a locked iPad and correlate its result in Home Assistant. Keep the dashboard available and the device quiet.

## Build in this order

1. Preserve the echo automation privately. Repeat a unique echo after the OS update and first unlock. Record the OS and Companion App versions, lock state and Local Push counter.
2. Create a test-only HA sender and a single pending request record. Generate an opaque ID per request, expire it after 30 seconds and reject a second request while busy. Send only a versioned token such as `v1:probe:example01`. A title filter selects candidate notifications.
3. Validate the entire token before use. Allow only the fixed probe operation and bounded alphanumeric IDs. Use the authenticated Companion App to claim a matching pending request through a serialized HA script. Reject unknown, expired or consumed IDs. Never select a Shortcut by an incoming name.
4. Route an accepted claim to a fixed, silent handler. Return the ID and status through a dedicated HA action. Build action data as a dictionary. Keep payloads out of logs. Distinguish sent, claimed, completed, rejected and timed out. A timeout after claim leaves the execution outcome unknown. Do not replay it automatically.
5. Record the workflow source where the compiler supports it. Document any native-only bindings and verify the imported actions on the device. Keep the helper off household dashboards and out of Apple Home.

## Acceptance tests

| Exercise | Pass condition |
| --- | --- |
| Home dashboard visible, then locked | Five fresh requests per state. Each completes once with the correct ID within five seconds. No prompt, screen wake, sound or app switch. |
| Sleep Focus and first request after overnight idle | Each completes while locked without disturbing the user. |
| Wrong title, malformed body, unknown command, duplicate, expired ID | No handler runs. The next valid request succeeds. |
| Lost acknowledgement and concurrent request | HA reports a timeout or busy result without double execution. |
| Wi-Fi loss and return | Stale work cannot run after reconnection. A fresh request succeeds. |
| Local transport | Record a Local Push counter change. Test WAN independence separately with device-scoped isolation if available. Leave it unverified if isolation is unavailable. |

These are proposed targets. Save measured results and failures separately. Stop and restore the echo if the bridge wakes the screen, requires interaction or executes an invalid request. Disable the test sender and clear pending work before restoring the previous automation.

## Boundary

No audio, arbitrary commands, permanent removals or household network outages in this goal. Once it passes, test one explicitly targeted announcement in a coordinated window. Verify the audible result independently of the software acknowledgement.
