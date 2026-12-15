# Routine requirements

These are design requirements, not claims that the routines have been implemented. Details in the local working record remain authoritative when this public summary omits household-specific information.

| Routine | Intended behavior | Open questions |
|---|---|---|
| Goodnight | Set lights and climate, stop media, deliver a message, then play quiet sleep audio with a timer. | Test announcement delivery and ensure the timer cannot stop later playback. |
| Good Morning | Bring selected lights up slowly, preserve lights already above the target, restore climate, provide a briefing, and start music. | Confirm speaker routing, personal calendar scope, reminders, and media sources. |
| Get Ready for Bed | Stop audio, announce bedtime, provide a briefing, set lights, and start music. | Verify speech can use the HomePod that heard the command. |
| Start Work | Set office lighting and fan, play a spoken sequence, and eventually start music. | Verify fan and light capabilities, response-speaker routing, and music source. |
| Cleaning Lights / Cleaning Done | Set inside lights for cleaning; afterward apply fixed defaults. Office behavior depends on a clear occupancy signal. | Check default levels and sensor reliability. |
| Away / Home | Provide voice-triggered behavior comparable to existing routines. | Verify device targets, notification scope, and a safe cutover. |
| Feed the Cats | Preserve the working Siri Shortcut and Home control path. | Avoid test feeding without coordinating. |
| Warm Up the Car | Trigger the car's configured climate preset. | Verify integration behavior before relying on it. |
| Seasonal reminders and music | Replace calendar and IFTTT chains with reminders and a one-track scheduled playback. | Verify dates, notification path, source, and no autoplay. |

Keep the existing paths active until their replacements are verified end to end.
