# Smart home purchasing policy

Adopted December 2026. This is a living procurement policy, not a replacement schedule or a device inventory.

## Objective

Reduce the number of vendor ecosystems, apps, proprietary hubs, and cloud dependencies over time while preserving reliable household functions. Home Assistant remains the primary integration and automation layer; Apple Home and Siri remain the household-facing control surface.

Replace equipment when it fails, becomes unsupported, stops meeting its requirements, or an independently justified upgrade is due. Do not replace working equipment solely to consolidate brands.

## Preferred vendors

| Vendor | Preferred use |
| --- | --- |
| **TP-Link (Tapo / Kasa)** | Default for indoor and outdoor plugs, wall switches and dimmers, light strips, cameras, and video doorbells. Evaluate Tapo robot vacuums as future candidates. |
| **IKEA** | Preferred for ordinary smart bulbs, physical remotes and buttons, and battery-powered sensors. Retain functioning TRÅDFRI equipment; evaluate newer Matter/Thread products as replacements. |
| **Shelly** | Specialist hardware for embedded relays, energy monitoring, Bluetooth proxies, and unusual electrical control requirements. |

These are preferred candidates, not blanket approvals for every product or firmware revision. Consider a different vendor when the preferred options cannot satisfy the actual functional, reliability, safety, compatibility, or lifetime-cost requirements.

## At end of life

- Replace commodity Wyze and Atomi/Tuya plugs with suitable TP-Link models, including equivalent independent outdoor outlet control where needed.
- Consider Tapo for Wyze cameras, doorbells, and light strips. For cameras, prefer models with documented local streaming (RTSP/ONVIF or suitably supported Matter camera functionality). Verify the exact model, including power requirements, live view, recording, and required event/notification behavior.
- Prefer Tapo for Kasa wall switch and dimmer replacements; prefer IKEA for replacement bulbs where appropriate.
- Retain existing IKEA bulbs and remotes and the working gateway until a replacement path has been validated. Check remote button events, grouping, and local control; do not assume full feature parity across generations.
- Retain Shelly for Bluetooth proxy capabilities and specialized controls. Avoid replacing a proxy with a simple plug that cannot fulfill its other role.
- Evaluate existing specialist ecosystems separately: ecobee for HVAC, Bond for RF controls, Orbit for irrigation, Flume and Ting for monitoring, Eufy for robot vacuums, and dedicated pet equipment. Safety, independent operation, and required functionality take priority over fewer brands.
- Do not change safety-critical devices, feeding schedules, or continuously powered equipment without a specific migration and rollback plan.

## Purchase acceptance checklist

Before purchase, confirm:

1. The exact model **and hardware/firmware revision** supports required functionality in Home Assistant; prefer a maintained native integration or documented interoperable protocol.
2. Essential actions and automations work locally wherever practical, including during an internet outage. Assess initial provisioning, vendor account requirements, and cloud-only features separately.
3. Prefer Matter, Thread, Zigbee, MQTT, or other documented protocols where they actually support the required capabilities. Matter certification alone does not establish feature parity or a compatible controller deployment.
4. Required physical controls, electrical ratings, weather resistance, independent channels, energy metering, event delivery, and safety/fail-safe behavior are preserved where applicable.
5. Household controls continue to work via Apple Home/Siri where needed, without duplicate or conflicting exposure.
6. A new proprietary hub, account, subscription, or unsupported custom integration has a clear justification. Consider the cost and ongoing maintenance burden, not just purchase price.
7. Backups and an explicit rollback plan exist for any replacement affecting automations, bridges, or other dependencies. Test before retiring the old device.

## Useful references

- [Home Assistant: TP-Link Smart Home](https://www.home-assistant.io/integrations/tplink/) — native local integration, supported devices, and feature limitations.
- [TP-Link: RTSP/ONVIF camera compatibility](https://www.tp-link.com/us/support/faq/4465/) — model and power-supply restrictions.
- [Home Assistant: IKEA TRÅDFRI](https://www.home-assistant.io/integrations/tradfri/) — legacy gateway and DIRIGERA integration options.
- [IKEA: Matter-compatible smart home range](https://www.ikea.com/us/en/product-guides/ikea-home-smart-system/ikea-matter-compatible-system-pub7ab815e0/).
- [Home Assistant: Shelly](https://www.home-assistant.io/integrations/shelly/) — native local device control and Bluetooth proxies.
- [Home Assistant: Matter](https://www.home-assistant.io/integrations/matter/) — controller, Thread, and supported installation requirements.
- [Wyze HA custom integration](https://github.com/SecKatie/ha-wyzeapi) — unofficial API and its limitations.

Review this policy as product availability and integration support change. Maintain detailed inventories and device-specific replacement notes privately, under the [public data and backup policy](data-policy.md).
