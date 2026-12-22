# Finding a pickup in Ableton Live

[TextTracker in Ableton Live — session screenshot and technical overview (PDF)](./TextTracker-Portfolio.pdf)

I built a working transcript navigation tool for audiobook and voiceover sessions. It connects recorded words to timecode so I can find a line in Ableton Live while following the script.

## Editing example

Suppose a narrator reads the name “Mira” throughout a chapter and we need to replace one occurrence. Here's an illustrative session.

| Timecode | Transcript |
| --- | --- |
| 00:02:14.320 | Mira stepped onto the platform. |
| 00:18:07.640 | The last train had left without Mira. |

I use the surrounding words to identify the second occurrence, navigate to it in Ableton and audition the replacement in context. The transcript gives me a starting point. I still choose the edit by ear, listening for the breath before the line and the room tone after it.

## How it adapts to a narrator

The tool learns an individual voice profile and builds a custom dictionary for unusual words and pronunciations. That matters in a long recording where the same character or place name comes up again and again.

I built this application with Codex. The example text and timecodes are fictional. No narrator recordings, voice profiles or client scripts are included.
