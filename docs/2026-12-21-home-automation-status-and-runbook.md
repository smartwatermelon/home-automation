# Home automation migration status and operator runbook

December 21, 2026 · Pacific time · Private household working copy

Start here if you are taking over the Alexa-to-Apple Home migration or operating the new Shortcuts compiler. This document records what works, what was deliberately retired, how to reproduce the deployment checks, and what remains before permanent Alexa retirement. The [progress ledger](2026-12-17-migration-progress.md) contains the full chronological evidence, legacy definitions, entity mappings, traces, and configuration hashes.

## Current status

**Daily controls are largely migrated. The reversible Alexa-off trial has started in Bedroom. Full retirement is still open.** The owner unplugged the Bedroom Echo after accepting one-time alarms on the Bedroom HomePod. Both recurring Echo alarms were verified Off. The next Office Echo trial was put on the calendar for Monday at 9 a.m. Pacific. Office Echo disconnection and the subsequent Siri tests have no recorded confirmation yet.

| Area | Verified state and remaining work |
| --- | --- |
| Alexa account | December 21 read returned 29 routines. Groundhog Day was the sole enabled routine. The owner explicitly deferred it and accepts omitting it. Keep registrations available during the trial. The last full inventory found 94 smart-home entries, 28 groups, and nine Echo hardware records among 16 device records. The Alexa online flag lagged the owner's report of unplugging Bedroom. |
| Voice controls | Siri acceptance includes Feed the Cats, Warm Up the Car, Start Work, Office Lights, Bedside Lights, Kitchen Night Lights, Gym Lights, and Get Ready for Bed. See the ledger for lighting and room-specific evidence. A saved scene pass and an audible Siri command establish different parts of the path. Full coverage across all HomePods and physical Kitchen HomeView remains open. |
| Home Assistant | Alexa Devices is disabled and unloaded. The Apple Home Network Check scene completes and writes WAN and probe results. Home Assistant speaker speech was retired at the owner's request. Apple Intercom for the existing Thursday trash reminder remains separate. |
| Routines and media | Start Work played SiriusXM 1st Wave on Office at 30%, set Jen's desk to 80% at 4000 K, turned on the ceiling light, and ran the fan at 16%. Get Ready for Bed played SiriusXM Spa on Bedroom at 10%. Goodnight played pink noise at 5%. These replace the identified Pandora routine dependency. Apple Music authorization in Music Assistant is deferred. |
| Schedules | Morning Speaker Volume ran at 3:15 a.m. and raised idle Bedroom from 5% to 30%. Native Apple Home sunrise and sunset schedules match the observed porch and kitchen transitions. Chanukah's HA sunset check correctly stopped outside the holiday. The in-season reminder is written and phone delivery is deferred. |
| Home and Away | Manual Arrive Home and Leave Home operate Ecobee and the Wyze global notification switch. Occupancy simulation and automatic Away Goodnight were retired by owner decision. The signed-in IFTTT inventory is still needed for any additional Wyze camera applets. Preserve the separate Resideo leak relay and native alerts. |
| Equipment | Gym LG WebOS pairing was repaired. The owner observed both LG and Apple TV turn Off and back On. The LG's status caught up about a minute after wake, following a WebOS reload. The unavailable Gym Music Assistant duplicate remains a bridge-cleanup candidate. Laundry HomePod rejoined Wi-Fi, updated to 27.3, and reported playing the test stream. |
| Christmas Tree | Apple Home still controls the Kasa tree plug. The owner unplugged the LIFX Luna after the audible click and bright-white recurrence. Accent sync is disabled and the Cleaning scripts omit the Luna. Historical color configuration is preserved in the ledger and backlog. |
| Recovery | The owner confirmed access to TILSIT — LEAVE ON from the intended recovery device. A fresh HA read on December 21 showed On. Never toggle it during testing. The outlet is not exported by the current HomeKit bridges. |
| Shortcuts authoring | Shortcuts ROMANO passed a real compile from the active ChatGPT conversation. MIMOLETTE separately verified native signing and import. No existing shortcut was changed. HomePod execution of personal Shortcuts was previously intermittent and remains separate from authoring. |

The tracked goal still reports Blocked from the earlier acceptance gate. Subsequent owner confirmations cleared the emergency access and Bedroom alarm requirements, and the Bedroom trial began. The full trial and retirement decision remain incomplete.

## Hosts and tools

| Tool or host | Role |
| --- | --- |
| **ROMANO** | Synology Docker host for HA, Music Assistant, and the OpenAI tunnel clients. Direct LAN endpoints are [Home Assistant](http://10.0.15.67:8123/) and [Music Assistant](http://10.0.15.67:8095/). |
| **MIMOLETTE** | Mac for the native Apple Home and Shortcuts apps, HomeClaw/HomeKit gateway processes, Cherri's macOS test, and native signing. Native import uses the signed-in household account. |
| **HA-MCP ROMANO** | Reads live HA state, history, traces, and configuration. Makes scoped changes using connector guidance and the current configuration hash when applicable. |
| **HomeClaw ROMANO** | Reads saved Home scenes and automations and controls supported accessories. Use the native Home app or `/Applications/HomeClaw.app/Contents/MacOS/homeclaw-cli` for supported edits the remote tools cannot perform. Keep the original HomeKit MCP available. |
| **Alexa MCP ROMANO** | Read-only account inventory for routines, devices, groups, and independent alarms. Routine disable and hardware disconnection are owner actions. |
| **Shortcuts ROMANO** | Compiles inline Cherri source via `compile_shortcut`. The tool returns an unsigned .shortcut payload in base64. MIMOLETTE signs it, and the native Shortcuts app handles review and import. |
| **Native iPhone or iPad apps** | HomePod alarms, Home scene media selection, personal automation checks, and vendor-account tasks. The Mac Shortcuts list does not cover iPhone-only automations. |

A migrated household control generally follows **Siri or Apple Home → Home scene → one bridged momentary switch → HA script or automation → device**. The switch resets after the script completes. Use **House Controls** as the intended grouping for these switches. Some live connector readbacks label the room HomeAssistant. Preserve stable scene and accessory IDs while reconciling names and visibility.

## Shortcuts authoring and deployment

The new path is **ChatGPT app → OpenAI Secure MCP Tunnel → ROMANO tunnel-client → ROMANO Cherri compiler → unsigned file → MIMOLETTE signing → native Shortcuts import**. The compiler can run without MIMOLETTE. Signing and importing still need the Mac or intended Apple device. The tool does not modify the installed Shortcuts library, trigger an installed shortcut, or edit a personal automation. For updates, edit the source, build a new artifact, and verify the imported shortcut's identity and its automation consumers before retiring its predecessor.

### Use the connector

1. In ChatGPT, select **Shortcuts ROMANO** and call `compile_shortcut` with a name and standalone Cherri source. A minimal example is:

   ```json
   {
     "name": "Shortcuts Smoke Test",
     "source": "alert(\"Shortcuts ROMANO check\", \"Shortcuts Smoke Test\")"
   }
   ```

2. Decode the returned `contents` locally to the returned `filename`. Inspect the action list and references. Cherri's custom or platform-specific actions still need testing on the intended Apple device.
3. Sign the reviewed file on MIMOLETTE with Apple's CLI. In its terminal, from the directory holding the decoded file:

   ```sh
   plutil -lint 'Shortcuts Smoke Test_unsigned.shortcut'
   /usr/bin/shortcuts sign --mode people-who-know-me \
     --input 'Shortcuts Smoke Test_unsigned.shortcut' \
     --output 'Shortcuts Smoke Test.shortcut'
   ```

4. In the native Shortcuts app, use **File → Import**, select the signed file, verify the preview, and choose **Add Shortcut**. Confirm the entry with `/usr/bin/shortcuts list --show-identifiers`. Run only a reviewed test on its intended device. The system CLI also supports `run`, `view`, and `sign`. [Apple's import guide](https://support.apple.com/guide/shortcuts-mac/apd02bffbaac/mac)
5. For a local build without the tunnel, use the [Cherri v3.0.0 release](https://github.com/electrikmilk/cherri/releases/tag/v3.0.0), verify the ARM64 macOS archive digest, and run the release executable against a source file on MIMOLETTE. Cherri can sign through macOS or emit an unsigned file with `--skip-sign`. Temporary smoke-test downloads were not installed on the system PATH.

### Operate or restore the tunnel

The deployed source and configuration live under `/volume2/docker/shortcuts-mcp` on ROMANO: `server.py`, `Dockerfile`, `compose.yaml`, the verified Cherri Linux x86-64 binary, and a private `.env`. The compiler image uses Cherri 3.0.0 and MCP SDK 1.26.0. The tunnel client uses `ghcr.io/openai/tunnel-client:v0.0.21`. The Platform registration is **Shortcuts ROMANO**, separate from HomeClaw, HomeKit, Alexa, and HA. The project reuses ROMANO's existing Tunnels Read + Use runtime credential via a read-only mount. The compiler container has no credential mount.

For a rebuild, restore the project files from the authorized ROMANO deployment or backup. If replacing the compiler binary, verify the official release digest for the host architecture. Keep the tunnel ID in the protected `.env` as `SHORTCUTS_TUNNEL_ID`. Do not copy credentials or `.env` into the repository. Create a new Platform registration only if the existing one cannot be restored. Windows, Linux, and alternate Mac hosts have not been acceptance-tested for signing or import.

From MIMOLETTE, use the system SSH client and the existing ROMANO host key. The Homebrew SSH binary returned a route error in the trial while the system SSH path authenticated successfully.

```sh
/usr/bin/ssh -o BatchMode=yes romano.local
cd /volume2/docker/shortcuts-mcp
sudo -n /usr/local/bin/docker compose --profile tunnel config --quiet
sudo -n /usr/local/bin/docker compose --profile tunnel up -d --build compiler tunnel-client
sudo -n /usr/local/bin/docker compose --profile tunnel ps
sudo -n /usr/local/bin/docker compose --profile tunnel logs --tail=30 tunnel-client
```

Look for a successful Platform metadata fetch, MCP initialization against `http://compiler:8080/mcp`, and HTTP 200 at the port shown for the client's local `/readyz`. The health port is ephemeral and inside the tunnel container namespace. In ChatGPT, install or select the matching custom MCP app. If tool discovery returns a failed optional `server/discover` probe, check whether standard MCP tool listing succeeds. The installed app did successfully list and invoke `compile_shortcut`. [OpenAI Secure MCP Tunnel guide](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)

The compiler listens only on an internal Docker network with no published ports, host mounts, or credentials. It runs unprivileged on a read-only root with temporary build storage, a 256 MiB memory limit, and a 20-second compiler timeout. The Synology kernel did not support the proposed CPU and PID quotas. To take only this connector down reversibly, stop its `tunnel-client` service from this Compose directory. Stop `compiler` too if authoring should be offline. Keep other Compose projects running.

### Recorded verification

- MIMOLETTE verified the Cherri release digest, compiled and signed a one-action fixture, imported it through the native preview, and inspected the alert action. **Cherri Smoke Test** remains a disposable library entry.
- A private peer container on ROMANO initialized MCP, listed the single tool, compiled an alert, decoded the result, and verified rejection of a path-like filename. MIMOLETTE signed the returned artifact.
- The OpenAI tunnel fetched its Platform registration, polled successfully, and reached readiness. ChatGPT discovered the tool and performed a real compile from this conversation. The returned file contained the expected alert and signed successfully on MIMOLETTE. The connector fixture was left unimported.
- Rebuilding the container and restoring the deployment after loss of ROMANO have not been tested as a full recovery drill. Keep the deployment files and protected runtime credential recoverable under the [data policy](data-policy.md).

## Resume the household migration

1. **Office trial.** Confirm the owner unplugged the Office Echo while leaving its registration. In normal use, try “Siri, office lights” and “Siri, start work.” Look for a single HA run, the expected device effects, 1st Wave on Office, and the switch reset. Keep the Bedroom Echo registered during its existing trial. Reconnect an Echo if a required behavior fails.
2. **Check HomeView and Shortcut consumers.** Verify the physical Kitchen HomeView shows the intended scenes and can invoke one. Inspect iPhone personal automations and the renamed Feed the Cats Shortcut before retiring old paths or changing bridge filters. Preserve the separate Thursday trash Intercom workflow. Use normal feeding and climate windows and check existing traces before repeating either action.
3. **Inventory Wyze IFTTT on the signed-in account.** Capture the trigger, camera, and action of each enabled applet. Manual Home/Away already covers the known global notification behavior in HA. Additional camera events need their own verified replacement. Keep the Resideo relay and vendor fallback.
4. **Complete the trial before permanent retirement.** Batch representative voice, scheduled, event-driven, and recovery checks with Alexa reversibly unavailable. Preserve TILSIT recovery access without cycling it. Resolve remaining exports, vendor dependencies, and Shortcut dispositions before removing registrations by explicit owner decision. Groundhog Day and new voiced briefings are optional.
5. **Thin Apple Home in small batches.** Capture existing filters, resolve native scene, hidden automation, HomeView and Shortcut dependencies, and verify both sides of any edit. The Gym Music Assistant duplicate and stale Echo Glow are candidates. Keep the canonical Gym Apple TV, the working Kasa Christmas Tree plug, paired bridge identities, and dedicated vacuum controls.

## Evidence and background

- [Migration goal and acceptance criteria](2026-12-17-migration-goal.md) and [chronological progress ledger](2026-12-17-migration-progress.md).
- [Routine and device backlog](alexa-migration-backlog.md), [Start Work inventory](start-work-inventory.md), and [December 18 closeout](2026-12-18-migration-closeout.md). These retain historical findings that later changes may supersede.
- [HomeClaw evaluation](homeclaw-evaluation.md), [foundation audit](foundation-audit.md), and [recovery and restore follow-up](foundation-next-stage.md).
- [Shortcuts investigation and deployment evidence](homepod-shortcuts-findings.md) and [private-data policy](data-policy.md).

Keep this household-specific runbook off public Git refs. Share a separately reviewed copy if needed.
