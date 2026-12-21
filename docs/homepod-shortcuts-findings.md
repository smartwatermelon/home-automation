# HomePod and personal Shortcuts findings

Updated December 21, 2026 · Local project record

**Current status:** The Shortcuts ROMANO compiler passed end-to-end authoring acceptance. The earlier investigation into unreliable personal Shortcut execution on HomePods remains parked. Apple Home scenes and Home Assistant scripts are the household routine path. See the [operator runbook](2026-12-21-home-automation-status-and-runbook.md).

| Observation | What it established |
| --- | --- |
| The Start Work shortcut turned on the bridged switch and spoke “Work mode is on.” | The iPhone and Watch each spoke the confirmation when invoked there. The shortcut eventually synced to both under the name **opera**. |
| The Office HomePod ran **What is the time**, including with an explicit request to run the shortcut. | The working shortcut uses the same **Speak Text** action as **opera** and the speech-only **Purple Acorn** test. The Office unit could run a personal shortcut and speak its output. |
| The Office HomePod initially failed to resolve the new shortcuts, then ran both after the 27.3 upgrade and restart. It later stopped resolving them again. | The improvement was temporary. The upgrade and restart occurred together, so their individual effects are unknown. |
| The Lounge HomePod recognized Andrew but failed to run shortcuts and returned errors for Reminders. | Voice recognition was working. Before reset, the failure also affected a Personal Content feature outside Shortcuts. Post-reset Reminders behavior was not checked. |
| The Lounge unit still failed after a factory reset and re-add. Both HomePods later failed in the same office with the paired iPhone nearby. | The comparison did not isolate the problem to the Lounge unit or its location. Home showed the Lounge unit on 27.3 and the same Wi-Fi as the iPhone. Personal Content was enabled and had been toggled during troubleshooting. |
| The Lounge HomePod successfully ran the native Apple Home command “Turn on Start Work.” HomeView also triggered a separate run. | Both native entry points reached the Home Assistant script without relying on personal Shortcuts. |

The root cause remains open. The observations show intermittent HomePod execution of personal shortcuts in this household. They do not establish a 27.3 regression, a hardware fault, or the behavior of Shortcuts in other households. No further reset or diagnosis is planned for this migration.

## December 19 inventory follow-up

The Mac Shortcuts CLI currently lists **Feed the Cats Shortcut**, **Trash Alert**, **Take out the trash**, **What is the time**, and **Cat Boxes**. The feeding Shortcut's current name is distinct from the accepted **Feed The Cats** Home scene. Its actions and current personal automation consumers still need inspection before reversible retirement. Preserve the Thursday trash Intercom path. The Mac CLI shows synced shortcut names and identifiers, but this read cannot establish iPhone-only automation or other household-account dependencies. The native Shortcuts window was unavailable during the check. No shortcut was run or edited.

## December 21 Cherri and ROMANO tunnel trial

Cherri 3.0.0 compiled a one-action fixture on MIMOLETTE and signed it through macOS. Verified the release archive against its published digest. Imported **Cherri Smoke Test** through the native Shortcuts import preview and verified the expected Show Alert action and message in the editor. The test shortcut remains installed as a disposable fixture. No existing shortcut, automation, or Home configuration was edited.

ROMANO's separate Compose project is `/volume2/docker/shortcuts-mcp`. The compiler container exposes one MCP tool, `compile_shortcut`, which accepts inline Cherri source and returns an unsigned file as base64. It has no published port, uses an internal Docker network, runs as UID 65534 with a read-only root filesystem, and has no host mounts or credentials. Temporary files live in a bounded tmpfs and are discarded after each build. Synology rejected the proposed CPU quota and discarded the PID quota. The running configuration retains the verified 256 MiB memory limit and a 20-second compiler timeout.

A temporary peer container on the compiler network completed MCP initialization, listed the tool, compiled an alert, decoded the result, verified its action identifier, and confirmed a path-like filename was rejected. MIMOLETTE signed the resulting ROMANO-built artifact. This tests the same internal endpoint the tunnel will target. The endpoint neither imports nor runs shortcuts. User review and native import happen on MIMOLETTE or the intended Apple device.

The separate tunnel service is staged in the same Compose file under the `tunnel` profile. It uses the existing ROMANO OpenAI runtime key by a read-only reference and can reach the compiler over the internal network. It is waiting for a distinct Platform tunnel ID. The current session has no Platform admin credential and no browser connection to the Platform UI.

After a new **Shortcuts ROMANO** tunnel is created in the same Platform organization/workspace as HomeClaw ROMANO, store its ID as `SHORTCUTS_TUNNEL_ID` in the project's private `.env`. Start the staged service with `sudo -n /usr/local/bin/docker compose --profile tunnel up -d tunnel-client` from the project directory. Verify the daemon registered and MCP initialization passed, register the custom app in ChatGPT, then run a harmless compile from the new connector. Keep the existing HomeClaw, HomeKit, Alexa, and HA tunnels in place. No existing connectors were reconfigured during this trial.

The owner created the separate **Shortcuts ROMANO** tunnel. Installed its ID in the private ROMANO project environment and started `shortcuts-mcp-tunnel-client-1`. The daemon fetched matching Platform metadata with the existing runtime key, initialized the internal Cherri MCP server using protocol 2025-11-25, and returned HTTP 200 from its local `/readyz` endpoint. The compiler remains isolated on the internal Docker network. ChatGPT app installation and a representative compile through that connector remain the final acceptance step.

After the owner prepared the app, ROMANO logged an OpenAI discovery request. The optional `server/discover` probe returned HTTP 400. Standard MCP initialization and tool listing then succeeded, with `ListToolsRequest` recorded by the compiler and HTTP 200. No connector-side compile has been verified because the app tool is still absent from this conversation's tool list.

ChatGPT connector acceptance passed. Called `compile_shortcut` through **Shortcuts ROMANO** from the active conversation. The returned base64 decoded to a valid one-action Shortcut containing the expected test alert and message, and MIMOLETTE successfully signed the returned artifact. This second fixture was not imported or executed. The first fixture already verified the native import path.
