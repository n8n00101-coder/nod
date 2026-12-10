---
name: cinematic-film
description: Cinematic Skill (MIT, Moh4696/cinematic-skill) narrated documentary films built entirely from code. Research/fact-check script, Wikimedia Commons archive photos with licences recorded, one continuous camera move, maps/stamps/counters landing on spoken words, synthesized SFX, music, captions. Use for history/documentary explainer videos, animated maps with routes/zoom/cinematic transitions.
---

Cinematic Skill is a free MIT Claude Code skill. Every frame is
drawn by code (Skia/Python), nothing is generated video, so renders
are repeatable and a new voice re-times the film automatically.

Workflow:
1. Story: research + fact-check, one idea per line, beat table.
2. Voice first for timing: scratch TTS, final voice any TTS/person
   recorded per section, split into timed lines. For Ajju: Divi
   Telugu + English words, zero "ah" filler sounds (trim isolated
   head segments, verify before assembly).
3. Images: Wikimedia Commons only free/PD, licence recorded in
   credits.md; non-free refused. Own/AI stills allowed.
4. Scene: Python places photos/cards/maps/stamps/counters on voice
   timing (doc.W(line, "word")), one continuous camera move,
   animated map routes, location movement, zoom, cinematic
   transitions. Nothing static >0.5s.
5. Review stills/contact strips, fix overlaps before draft.
6. Sound: synthesized SFX + optional score ducked under voice,
   loudnorm, burned captions + SRT.

Setup: pip install skia-python numpy pillow (needs libEGL on
Linux), ffmpeg on PATH. Example: Wright brothers "Twelve Seconds".
Frame+audio check every render; poor quality = report plainly,
never present as success. Paid parts of reference workflows
(ElevenLabs, kie.ai, ProvenTube, comment-gated prompt packs) held.
