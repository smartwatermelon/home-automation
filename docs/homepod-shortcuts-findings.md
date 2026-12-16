# HomePod and personal Shortcuts findings

December 15, 2026 · Local project record

**Status: investigation parked.** Apple Home scenes and Home Assistant scripts are the household routine path. Custom spoken responses are optional.

| Observation | What it established |
| --- | --- |
| The Start Work shortcut turned on the bridged switch and spoke “Work mode is on.” | The iPhone and Watch each spoke the confirmation when invoked there. The shortcut eventually synced to both under the name **opera**. |
| The Office HomePod ran **What is the time**, including with an explicit request to run the shortcut. | The working shortcut uses the same **Speak Text** action as **opera** and the speech-only **Purple Acorn** test. The Office unit could run a personal shortcut and speak its output. |
| The Office HomePod initially failed to resolve the new shortcuts, then ran both after the 27.3 upgrade and restart. It later stopped resolving them again. | The improvement was temporary. The upgrade and restart occurred together, so their individual effects are unknown. |
| The Lounge HomePod recognized Andrew but failed to run shortcuts and returned errors for Reminders. | Voice recognition was working. Before reset, the failure also affected a Personal Content feature outside Shortcuts. Post-reset Reminders behavior was not checked. |
| The Lounge unit still failed after a factory reset and re-add. Both HomePods later failed in the same office with the paired iPhone nearby. | The comparison did not isolate the problem to the Lounge unit or its location. Home showed the Lounge unit on 27.3 and the same Wi-Fi as the iPhone. Personal Content was enabled and had been toggled during troubleshooting. |
| The Lounge HomePod successfully ran the native Apple Home command “Turn on Start Work.” HomeView also triggered a separate run. | Both native entry points reached the Home Assistant script without relying on personal Shortcuts. |

The root cause remains open. The observations show intermittent HomePod execution of personal shortcuts in this household. They do not establish a 27.3 regression, a hardware fault, or the behavior of Shortcuts in other households. No further reset or diagnosis is planned for this migration.
