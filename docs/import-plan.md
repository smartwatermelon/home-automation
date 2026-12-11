# Configuration and source import plan

The public project record is intentionally incomplete. The running systems, encrypted backups, and local inventory contain information not yet reviewed for public release.

| Source | What it can contribute | Limitation |
|---|---|---|
| Home Assistant | Automation, script and scene definitions; integration and bridge documentation; sanitized examples. | UI-managed configuration and internal storage may hold credentials or identifiers. Export through supported interfaces and review each item. |
| Apple Home | Rooms, accessories, groups, scenes, automations, and Shortcut dependencies. | Existing tooling does not expose all action details. Bridge configuration is not a complete Home export. |
| Alexa and IFTTT | Existing routine behavior, triggers, and external linkages. | Exclude private service URLs, account data, and precise household schedules. |
| Music Assistant | Provider and player relationships, automation capabilities, and known limitations. | Credentials and private playback history are excluded. |
| Container and MCP services | Reviewed Compose examples, non-secret source code, dependencies, and operating instructions. | Nearby authentication files and tunnel credentials must not be copied. Check source ownership and licenses before publication. |

## Workflow

1. Capture a dated, read-only inventory and record known gaps.
2. Classify each proposed file as public, sanitized example, or private operational material.
3. Replace sensitive values with explicit placeholders. Preserve enough structure to understand behavior, but do not present examples as ready-to-deploy live settings.
4. Review the changes, scan for likely secrets and private identifiers, and verify what is actually staged.
5. Record the source, date, assumptions, and validation limits with the import.

Do not create automatic exports, deployment, or synchronization until their scope and security have been reviewed. Preserve working Alexa and Home paths during migration.
