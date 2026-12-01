---
name: stickman-documentary
description: Make a faceless stickman puppet documentary video from a topic or script plus a voiceover. Use for stickman, sticky-man or puppet explainer video requests. Use writing-and-content for the script alone and video-links for saving an existing video.
---

The engine is the ThanksAI sticky-man plugin (scanned: ffmpeg/ffprobe subprocess only). It turns a topic into ideas, a script, then — after a voiceover exists — a code-drawn 1080p MP4 with music and sound effects. Languages include English, Telugu and Hindi; lengths 3–15 minutes at 16:9.

Decisions this task needs:

- Format, language and length come from the user; ask only what is missing.
- The voice drives timing and is never cut. Without a voiceover, deliver the script and stop at the recording step.
- Characters are original puppets. Real people get a generic puppet with a name tag, never a likeness, logo or copied design.
- Every spoken number appears on screen. A fact presented as true needs a source line or comes out; never invent statistics.
- Vertical output is full-frame crop/pan only. The engine's blurred-background vertical mode is disabled.

Failure cases:

- Do not run the plugin's setup script or its ASR model download; both are held. Use the prebuilt renderer environment and pause-based timing, and say timing was estimated for non-English voiceovers.
- A voiceover that does not match the script needs the final script text before rendering.
- Long renders take minutes per video minute; report progress instead of going silent.

Evidence before claiming done: contact-sheet stills looked at, ffprobe facts (resolution, duration, codecs), frame checks at several timestamps, and loudness near −14 LUFS. Name anything not checked, especially a listening check.
