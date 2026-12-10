---
name: openmontage
description: OpenMontage agentic video production pipelines (external AGPL-3.0 tool). Zero-key route: free stock footage, Remotion components, local TTS, FFmpeg. Use for explainer, documentary montage, pitch and talking-head video production planning and rendering.
---

OpenMontage is an external open-source video production system
(AGPL-3.0) driven by a coding agent: research, script, asset
sourcing, edit, render. Run it as an external tool only; never copy
its code into Julie or other products.

Rules:
- Zero-key route only: free stock/open-archive footage, Remotion
  components, local Piper TTS, FFmpeg. Paid providers (Veo, Kling,
  fal, ElevenLabs, HeyGen) stay held — no API keys, no purchases —
  unless the user supplies their own keys.
- Setup: Python 3.10+ venv, `pip install -r requirements.txt`,
  `npm install` in remotion-composer.
- Zero-key demos: `python render_demo.py --list`.
- Frame-check every render before presenting it; if quality is
  poor, report that plainly instead of delivering it as success.
