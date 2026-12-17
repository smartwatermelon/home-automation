# HomeClaw evaluation on MIMOLETTE

December 17, 2026

HomeClaw 1.0.17 from the Mac App Store is a viable replacement for device control, home organization, and automation management. The installed stdio MCP lacks scene creation and editing. HomeClaw's bundled CLI supports both operations, so connector-only scene management requires an additional MCP implementation or a version that exposes those actions.

| Check | Result |
| --- | --- |
| Live inventory and characteristic reads | One home and 186 accessories. All seven requested values for the trial lamp refreshed successfully. |
| Device control | Changed the Stereo Cabinet Lamp from 100% to 99% brightness and restored 100%. Fresh reads confirmed both values. Repeated with the desktop locked. |
| Rooms and zones | Created a disposable room and zone, added and removed zone membership, and renamed the room. Read the new name through MCP, then removed both objects. Repeated with the desktop locked. |
| Bulk room assignment | Dry run distinguished a proposed move from an accessory already in its target room. Applying moves and renaming existing accessories remain untested. |
| Scenes | Created and edited a disposable scene using the bundled CLI and read back its edited action over MCP. Deleted it without triggering it. Repeated with the desktop locked. |
| Automations | Created a disposable time-based automation linked to the test scene, renamed it in place, read it back, and deleted it before its scheduled time. Repeated with the desktop locked. |
| Gateway | A temporary authenticated loopback instance of the existing gateway software exposed 10 tools and returned live HomeClaw status while locked. An unauthenticated request received HTTP 401. |
| ROMANO and startup | Existing connector still serves production traffic. ChatGPT-to-ROMANO routing passed. Recovery after logout, display sleep, or reboot remains unverified. |

The App Store build needed initial permission to access Apple Home in the MIMOLETTE desktop session. No Xcode signing setup was needed. Logged-in screen lock worked for the operations above. The test did not exercise a logged-out session or a FileVault unlock.

Before cutover, test startup after reboot and decide whether direct scene creation and editing need to be available through the connector. Review the management actions exposed by the trial gateway.

## Parallel ROMANO trial

The MIMOLETTE user LaunchAgents `com.andrewrich.homeclaw-trial.stdio` and `com.andrewrich.homeclaw-trial.https` serve the App Store build via loopback port 19252 and LAN HTTPS port 19253. The HTTPS listener accepts the ROMANO source address, uses the existing MIMOLETTE TLS certificate, and forwards to a gateway with a separate bearer token. The gateway exposes eight tools with webhook and configuration omitted. A direct call to the excluded webhook tool was rejected.

On ROMANO, `/volume2/docker/homeclaw-trial/compose.yaml` uses the separate HomeClaw ROMANO Platform tunnel. It uses the existing control-plane credential and CA bundle by reference, and a separate upstream authorization file. The existing HomeKitMCP tunnel container continues to run. The new tunnel container started, fetched the Platform registration, and negotiated MCP with HomeClaw 1.0.17.

A test from ROMANO negotiated MCP over the authenticated HTTPS endpoint, read live status, created a disposable room, read it back, and verified its removal.

The user registered the ChatGPT app. Tunnel metrics confirmed successful initialization and tool discovery. On December 17, a fresh Codex session called HomeClaw ROMANO through the registered app. Status returned ready, one home, and 186 accessories. A live read of the trial lamp refreshed all seven requested characteristics successfully. The scene tool advertised list, get, and trigger. Direct creation and editing still use the bundled CLI.
