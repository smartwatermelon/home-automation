# Milestone 2.3 · Targeted Intercom

**Accepted for three destinations on December 23, 2026.** A listener confirmed that each of three distinct phrases played in the intended area. Additional rooms require separate acceptance.

## Test record

The [bridge](milestone-2.md) and [command dispatch design](milestone-2-1.md) preceded a single-room pilot. In that pilot a listener heard Siri, music resumed, and delivery worked with the iPad locked and the display off.

The multi-room test used one request per destination. A silent simulation accepted each allowed room and rejected a whole-home destination. Inspection of the synced shortcut confirmed three distinct single-room selections before live testing.

| Route in test order | Sent to completion | Listener result |
| --- | ---: | --- |
| A | 3.46 s | Correct area |
| B | 2.57 s | Correct area |
| C | 3.00 s | Correct area |

Home Assistant recorded a claim and completion for each matching request. These intervals measure software acknowledgments. Only the listener verified audio placement. One trial per room does not establish long-term reliability. Overnight recovery remains separate and WAN isolation was waived.

## Expansion · December 23, 2026

Five more routes are enabled. The two synced shortcuts have distinct notification title filters. All eight branches matched distinct single-room selections in the same home. A template simulation routed the original three to the first shortcut and the new five to the second. It rejected an excluded room, an unknown name and a whole-home request.

After reading back the updated sender and gate, we sent one request per new route. Each request had one matching claim and completion in Home Assistant history. In test order, elapsed times were 3.56, 2.56, 2.43, 2.64 and 2.63 seconds. Listener confirmation of the five new destinations is pending. The original three were not replayed during this expansion.

Keep the supported set at eight. Manage future phrases and automation callers in Home Assistant.

## Operation and rollback

- Supply one allowed destination and a short, non-sensitive phrase of up to 180 characters. The passive notification carries a request token. The iPad claims it and receives the destination and phrase through the gate.
- Each exact room match runs its own Intercom action before acknowledging. There is no broadcast fallback or automatic replay. Check the request record before manually repeating a timed-out announcement.
- Keep the gate and diagnostics internal. The iPad must be powered and able to reach the local server.
- For expansion, stage a separately filtered shortcut and leave the working paths intact. Check native room selections against their branches before expanding both allowlists. Test silently, then confirm actual placement with a listener.
- If routing fails, stop new requests, allow outstanding work to expire, and disable the affected trigger. Restore the previous sender and gate together before resuming accepted routes.
