---
name: tesseract-motion
description: Plan a Tesseract motion-graphics edit — layers, eased keyframes, masks, karaoke captions and audio gain curves — as a project spec or brief. Use for motion graphics, animated diagrams, kinetic type or graphic-beat video requests. Use stickman-documentary for puppet explainer films and writing-and-content for the script alone.
---

Tesseract by Mirage is a free local creative engine an agent drives through its `tsrct` CLI (pinned version 0.8.0). Nod is chat-only and cannot run that binary, so this skill produces the project spec and brief; rendering needs an external host (a Linux/Windows/macOS machine or cloud agent) with the pinned CLI installed and checksum-verified. Never claim Nod rendered a video.

A good spec carries:

- A hook title at the top in the first seconds, then a graphic beat about every 3 seconds — no long stretches of plain footage with nothing changing.
- Layers with eased keyframes (ease-out entrances, no hard pops), masks/track mattes so graphics never cover a face, person or the main subject, and adjustment layers for colour.
- Karaoke captions at the bottom with per-character or per-word highlight, placed in the scene's free zone; if the subject sits at the bottom, move captions to a free zone instead of covering the subject.
- An audio gain curve: music ducked under narration, constant perceived level from the first second, sound effects matched to graphic events.
- Full-frame vertical only for 9:16. Blur-pad or letterbox vertical output is banned.

Decisions this task needs:

- Topic, language, format (16:9 or 9:16) and length come from the user; ask only what is missing.
- The beat plan follows the script's sentences; the voice drives timing and is never cut. Without a script, deliver the script first and stop.
- Every spoken number appears on screen. A fact presented as true needs a source line or comes out; never invent statistics.
- Licence: Tesseract is free for our own videos while annual business revenue stays under US$1,000,000. The engine must not be offered as a service to others or used to build a competing product. Output ownership stays with the creator.

Failure cases:

- The Linux bundle has no H.264 encoder: MP4 export on Linux needs the external-ffmpeg backend with libx264 + AAC. The engine also needs a working Vulkan driver; if the host lacks one, say rendering is blocked on the host, not that the spec failed.
- If no render host is available, deliver the spec plus a ready-to-run brief (pinned CLI version, checksum step, export flags) and name the missing host plainly.
- A spec is not a film. Do not report views, quality or "done" for a video that was never rendered.

Evidence before claiming done: the spec itself (beats with times, caption zones checked against subject positions, gain curve), and — only when a host actually rendered — ffprobe facts (resolution, duration, codecs), frame checks at several timestamps, and loudness near −14 LUFS. Name anything not checked, especially a listening check.
