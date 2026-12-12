---
name: p5-brush
description: Natural-media drawing with p5.brush v3.3.2 (MIT, Alejandro Campos Uribe) — watercolor fills with bleed/granulation, marker, charcoal, pencil, spray and hatch strokes, vector fields. Use the standalone WebGL2 build (library/dist/brush.js, no p5.js needed) for painted story backgrounds, watercolor scenes, and realistic black-marker lecture/whiteboard strokes. Full library, source, docs and examples are in library/; read library/llms.txt and library/docs/standalone.md before coding.
---

# p5.brush — painted & marker drawing

Upstream: https://github.com/acamposuribe/p5.brush — v3.3.2, MIT License,
Copyright (c) 2023-2026 Alejandro Campos Uribe (see `library/LICENSE.md`,
kept with every copy). Installed whole except `.git`, upstream `.github` CI, and the 12 MB demo gif.
Do NOT run the repo's npm test/build/CI or install its devDependencies; the
prebuilt `library/dist/brush.js` standalone build is all we use. (Scanned
2026-12-12: no install scripts; no fetch/XHR/eval/WebSocket/cookie/
localStorage/child_process/process.env in src or dist/brush.js.)

## Standalone usage (preferred — no p5.js, WebGL2 browser only)

```html
<script src="library/dist/brush.js"></script>  <!-- global `brush` -->
<script>
const W=1280,H=720;
brush.createCanvas(W,H,{parent:document.body,pixelDensity:1});
brush.scaleBrushes(5);              // ONCE only — calls compound. ~3 for 600px, ~5 for 1280px
brush.angleMode(brush.DEGREES);
brush.seed(7); brush.noiseSeed(7);  // reproducible; re-seed per frame for stable animation
brush.clear('#f2e7d0');
brush.push(); brush.translate(-W/2,-H/2);   // WebGL origin is center -> top-left coords

brush.noStroke(); brush.fill('#17566e',225);          // watercolor fill, opacity 0-255
brush.fillBleed(.15,'out',null,.6);                   // edge bleed 0-1
brush.fillTexture(.65,.45);                           // granulation, pigment ring
brush.polygon([[0,425],[1280,415],[1280,720],[0,720]]);

brush.noFill(); brush.set('marker','#151515',1.1);    // brush, color, weight (~0.5-1.5)
brush.spline([[90,118],[330,108],[560,116]],.4);     // ONE spline per stroke, never segments
brush.line(50,50,550,550);
brush.circle(940,330,92,.25);                         // radius, hand irregularity 0-1

brush.noFill(); brush.hatchStyle('marker','#151515',.55);
brush.hatch(13,55,{rand:.15}); brush.polygon(pts); brush.noHatch();

brush.pop(); brush.render();        // REQUIRED flush; paper "dries" here
</script>
```

Built-in brushes: `pen rotring 2B HB 2H cpencil pastel crayon charcoal spray marker`.
Fields: `brush.field('hand'|'curved'|'zigzag'|'waves'|'seabed'|'spiral'|'columns')`,
`brush.wiggle(n)`, `brush.noField()`. Also: `rect arc beginShape/vertex/endShape
flowLine wash mass image add` (custom tips) — full API in `library/llms.txt`.

## Rules that matter (from upstream + our test)

- Fills in the same frame bleed into each other (wet-in-wet); call
  `brush.render()` between layers that must stay crisp.
- Draw a polyline as ONE `brush.spline(points, curvature)` — segment-by-segment
  restarts pressure and beads the ink. Third value per point = pressure.
- Group strokes by colour/brush type; colour switches force a composite pass.
- `scaleBrushes()` once at setup. One canvas per size, reuse it
  (`brush.load(canvas)` to switch); browsers allow few WebGL contexts.
- No text API: lettering/captions are a separate layer (DOM/canvas2d/ffmpeg),
  drawn after brush geometry. Marker lettering must be stroke paths, not fonts,
  if it has to look hand-drawn.
- Animation: redraw + `render()` per frame, re-seed for stability; for a live
  growing stroke, snapshot with `createImageBitmap` and `brush.image()` it back
  each frame (recipe in library/docs/standalone.md).

## Our uses

- **Painted story film:** watercolor sky/sea/land bands (wavy-top polygons,
  layered fills), silhouette ship/figures (dark fill + charcoal edge), marker
  foam splines, spray texture. Render backgrounds once as PNG plates, then
  animate camera/characters over them in ffmpeg — do not re-simulate watercolor
  per frame.
- **Lecture whiteboard (TESTED 2026-12-12, do not repeat my mistake):** the
  built-in `marker` brush is a GREY translucent highlighter with beaded dark
  dots at stroke ends/joints — it is NOT a black board marker, and marker
  hatch outlines dot badly. Use `rotring` weight 2-3 for clean thin black
  board strokes (pen = grainy, HB/2B/charcoal = speckled pencil). Single
  splines with slight hand wobble, circle with irregularity for circling.
  Draw-on = reveal spline points progressively.

## Limits / honest notes

- WebGL2 required. Headless = Chromium SwiftShader
  (`--headless=new --use-angle=swiftshader --enable-unsafe-swiftshader`);
  many full-canvas watercolor fills are SLOW on CPU rendering — keep plates
  ≤1280x720, pixelDensity 1. Measured here: full watercolor ocean plate
  85 s, stroke-only page 17 s (SwiftShader, 1.5 CPU). Real GPU/phone
  is far faster (upstream: ~1 ms per small fill on a fast GPU).
- Watercolor colours mix SPECTRALLY: a yellow sun-path fill over teal sea
  turned into a green blob, and pale cream sails nearly vanished over peach
  sky (my first test). Use saturated/dark fills for subjects, dry layers
  with render() between sky/sea/subject, and pen strokes (not fills) for
  light reflections/foam.
- It is a drawing engine, not an illustrator: composition, anatomy and story
  are still the agent's job. Procedural polygons read as stylized painting,
  not photoreal or professional illustration.
- p5 build (`dist/p5.brush.js`) needs p5.js 2.x and different setup — do not
  mix the two builds' APIs (see library/llms.txt top table).
