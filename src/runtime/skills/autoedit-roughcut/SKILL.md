---
name: autoedit-roughcut
description: Plan or run a free local dialogue rough cut — read transcript meaning, build the sentence/take graph, cut long pauses, filler-only fragments, false starts and weaker repeated takes with reasons, keep the stronger take, and QC the render. Use for dialogue cleanup, rough cuts of talking footage, removing silences or bad takes. Use writing-and-content for the script alone.
---

A rough cut cleans dialogue. It is not a finished edit and never proves taste. The editing brain is the procedure below; transcription, similarity scoring, rendering and QC are hands that serve it. No subscription, paid model call or network service is required for the core pass.

Work in this order:

1. Read the meaning first. Get a word-level transcript with timestamps from a local transcriber when one is available in the workspace, or work from a transcript the owner supplies. Read what each sentence means before deciding any cut; never cut from timings alone. If no transcript can be produced, say which dependency is missing and stop — never invent words or timings.
2. Build the sentence/take graph. Group utterances that say the same thing, mark restarts where an incomplete try is followed by the same line restarted, and note each take's completeness, filler load and sentence ending.
3. Decide keep/cut with reasons. Cut long pauses down to a natural breath, filler-only fragments, and incomplete restarts. Among repeated takes keep the stronger one: complete sentence ending, fewer fillers, cleaner delivery; a later complete restart usually wins. A short complete line repeated for emphasis is meaning, not a retake — keep it. Every cut needs a reason that can be stated; a cut without a reason does not happen.
4. Assemble with pacing. Produce an editable EDL of keep/cut ranges with reasons before rendering. Pauses between kept lines should feel like speech, not gaps. The original file is never overwritten.
5. Review the EDL before delivery. Check each cut reason against the transcript meaning. A meaningful repeat cut by mistake, or a stronger take dropped, means rework — never ship an unreviewed plan.
6. Render and QC only with evidence. When the workspace can run ffmpeg, render the rough cut and verify: streams present, output shorter than input, no long silence left, and the kept content words still heard in a fresh transcript of the output. A failed check means rework, not delivery.
7. Record mistakes. When a decision or check was wrong, record what happened and the corrected rule so the same wrong cut is caught next time.

Failure cases:

- Missing transcriber, ffmpeg or media access: deliver the EDL plan from any transcript actually available, name the missing piece exactly, and do not claim a render happened.
- Speech in a language whose filler set is unproven: cut only pauses, restarts and clear repeats; treat filler removal as unproven for that language and say so.
- A transcript with no sentence punctuation: completeness is judged from restart structure and take overlap, and uncertain takes stay in with the uncertainty named in the EDL.

Evidence before claiming done: the EDL itself with a reason per cut, the review result, and — only when a render actually ran — ffprobe facts, the longest remaining silence, and kept-word recall from the output transcript. Name who ran each stage and anything not checked, especially a listening check.
