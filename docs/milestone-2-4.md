# Milestone 2.4 · House announcements

**DONE · December 23, 2026.** Home Assistant manages spoken messages through the [eight existing Intercom routes](milestone-2-3.md). The iPad configuration is unchanged.

## Using House announcement

Select one configured room or explicitly choose **Whole home**. Supply a short, non-sensitive message with at least one letter, up to 180 characters. Turn on **Preview without speaking** to traverse the route list without dispatching. An empty or unknown destination never expands to all rooms.

Whole home visits the eight accepted rooms in sequence. Nearby listeners may hear a delayed repeat. Devices outside that list are excluded. A room receipt confirms shortcut execution only. Delivery can stop partway through the list.

| Caller | Speech scope | Existing behavior retained |
| --- | --- | --- |
| Start Work | One room, spoken lines combined | Lighting, fan and existing media actions |
| Get Ready for Bed | Whole home | Lighting and bedtime audio |
| Goodnight | Whole home | Climate, lighting and bedtime audio |
| Seasonal sunset reminder | Whole home | Calendar check and persistent notification |
| Weekly trash reminder | Whole home | Separate Apple Reminder and conversation reply |

The callers start speech asynchronously so other routine actions can finish independently. Personal prompts, phone push, music migration and safety alerts are outside this change.

## Delivery and verification

- One announcement runs at a time. Concurrent calls are dropped. Away mode, iPad Focus or unavailable guard states suppress new sends. A missing or mismatched acknowledgment stops the sequence without replay.
- Preview traversed eight distinct routes. Invalid destinations and blank text were rejected. A live single-room call returned a matching receipt and the player reported playing afterward. Each of the five enabled callers passed a preview with its saved message and destination. Full routines were not triggered for testing.
- One live Whole home request completed in 44.7 seconds. History showed eight distinct requests, each sent, claimed and completed once. The listener found the delay acceptable. Keep sequential delivery. Individual speaker placement was not rechecked during this run.
- The calling client timed out while Home Assistant continued. Check the running script and receipt history before considering another send.
- To verify a real run, compare each request's sent, claimed and completed states by token. Confirm audible placement separately. Avoid replaying a whole sequence after a partial result.

## Rollback

Disable the weekly spoken automation and remove the four added announcement calls. Stop the announcement script to prevent further room dispatches. An already submitted message can still play. Leave the underlying room scripts, device shortcuts and independent reminders intact.
