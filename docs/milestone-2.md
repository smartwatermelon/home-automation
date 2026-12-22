# Milestone 2 — Shortcuts and audio

**December 22, 2026 · Core bridge feasibility passed. Production acceptance remains open.**

The iPad must remain usable for Apple Home, Siri, alarms and docked audio. Home Assistant (HA) decides when to act. The iPad runs native Shortcuts. The Mac can route audio through Airfoil without hosting the iPad automation. A foreground-only automation server would displace the dashboard.

## What we built

1. Verified the [compiler](shortcuts-authoring.md) with a one-action fixture. It produced an unsigned workflow. The operator configured the live automation on the iPad.
2. Registered the HA Companion App on iPadOS 27, allowed notifications and checked the device-specific notification target.
3. In Companion App settings, opened the server's **Internal URL** row, confirmed the home network and enabled Local Push. The server overview reported **Available**. An ordinary WebSocket connection alone had not enabled Local Push.
4. In Shortcuts, selected the Notification trigger for Home Assistant and filtered on an exact, dedicated title. Enabled Automation and left Notify off. HA sent passive notifications with sound disabled.
5. Used the Companion App's **Perform Action** with `logbook.log`. First returned a fixed message, then inserted the notification Message variable. Only harmless test strings were sent.

## Probe record

| Probe | Observation | HA send record to log entry |
| --- | --- | ---: |
| 0001 | Notification seen while Local Push was disabled. Delivery route inferred only. | — |
| 0002 | Notification seen and Local Push counter increased to one. | — |
| 0003 | Foreground setup test returned the fixed acknowledgement. | 536 ms |
| 0004 | Locked, screen off. Fixed acknowledgement, no visible activity. | 644 ms |
| 0005 | Repeated locked test. Same result. | 655 ms |
| 0006 | Exact echo of a unique body. Lock state unrecorded. | 638 ms |

Times use HA notification entity timestamps and logbook timestamps rounded to the nearest millisecond. Fixed replies were matched by time. Only 0006 identified the request in its reply. Only 0002 had an observed Local Push counter increment. These tests do not prove offline delivery, reliable overnight operation or successful audio playback.

## Decisions and remaining work

- Keep notification bodies free of private text. [Local Push](https://companion.home-assistant.io/docs/notifications/notification-local/) can [fall back to remote push](https://contributors.home-assistant.io/companion/mobile-app-api/notifications/). The prototype logs the body verbatim.
- [Next goal](milestone-2-1.md) covers command validation, correlated replies and recovery. The existing echo is the rollback point.
- Audit synced Shortcuts and their consumers before renaming or removing anything. Separate household commands from utilities, internal helpers and retirement candidates. Folder placement alone does not restrict Siri.
- Test local speech, Intercom room selection and each provider separately. Check the dock, Airfoil Satellite after idle, Siri and native alarms before retiring the existing speaker.
- Replace work and bedtime playback, check indirect dependencies and verify timer behavior before removing Music Assistant. Preserve fallback paths.

See the [Companion App action reference](https://companion.home-assistant.io/docs/integrations/siri-shortcuts/) and [notification options](https://companion.home-assistant.io/docs/notifications/notifications-basic/). Keep operational identifiers and raw traces private.
