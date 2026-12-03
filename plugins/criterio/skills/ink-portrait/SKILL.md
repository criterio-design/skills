---
name: ink-portrait
description: Turn any photo of a person into a soft ink drawing with a 45° halftone, in one colour, that dissolves into the page and draws itself in. Use for testimonial portraits, team pages, author bylines or any face that should read as illustration instead of photo, when a site wants portraits to blend with its ground, or when someone asks for a watercolour, engraving, stipple, dithering or halftone look on photos.
---

# Ink portrait

A photo of a person, drawn in the page's ink: washes for the shadows, dots for the mid-tones, paper for the lights, and edges that fade into the ground. All of it on a 2D canvas, from the photo itself; nothing is pre-rendered. The Vault piece "Ink Halftone Portrait" is the working code.

The ink is one colour, the text colour of the section (`--ink-color`), so the portrait belongs to the page. The paper is the page's own ground: the canvas only paints ink, with alpha.

## 1. Frame the photo

- Draw it into the frame with **cover** (it must fill the frame: a before/after or a card shows no gaps). Centred; held by its top when it is taller than the frame.
- Then **measure the head** from the subject mask (step 2): the first rows of the subject, their width at the 80th percentile (a bun or a quiff doesn't count) and centre. Zoom and move the photo so every head is the same share of the frame (≈ 0.48 of the width, top at ≈ 9 % of the height). Never zoom below cover, never leave a gap.
- Work at `devicePixelRatio` capped at 1.5: it is soft drawing, not detail.

## 2. Find the person (the paper is everything else)

In order:
1. **A transparent PNG**: its alpha.
2. **A plain backdrop** (studio grey, white wall, coloured seamless): flood from the sides and the top of the photo, not the bottom (the subject is there). A pixel joins the backdrop when it differs from its neighbour by < 0.022 and from the backdrop colour carried along the way by < 0.075 (that colour updates slowly, 0.7 % per step, so gradients pass and hair doesn't), and never more than 0.2 from the median edge colour. Seed only edge pixels within 0.12 of that median: hair touching the top edge must not start the flood. Grow the mask by a hair (blur, `smoothstep(0.55, 1)`) to take the halo with it.
3. **A busy backdrop** (bookshelves, a room; fewer than ~60 % of the edge pixels near the median): MediaPipe's selfie segmenter (`@mediapipe/tasks-vision`, `selfie_segmenter.tflite`, ~250 KB model, CPU delegate, `IMAGE` mode, confidence mask). Load it only when such a photo appears and say so ("Finding the person…"); keep the flood as the fallback if it can't load.

White clothes on a white backdrop key out with it. Choose sample photos where the clothes contrast with the background.

## 3. Tone: from photo to wash

- Levels from the subject only (2nd and 98.5th percentile of the luminance inside the mask).
- Darkness = `(1 − level)^1.55`: skin stays paper, hair, eyes and shadows go to ink.
- Pigment grain: multiply by `0.86 + 0.28 · noise(x/5.5, y/5.5)` (CSS px). Blur ≈ 1 px: a wash, not a photo.
- Vignette: an oval centred a little above the middle, its radius jittered by two octaves of noise, fading from r 0.33 to 0.48. The shoulders and the top of the hair dissolve; there is never a straight cut.

## 4. Halftone

Round dots on a 45° grid, cell 3.5 CSS px (2.5 fine – 7 coarse):

```js
var u = (x + y) * 0.7071 / dpr, v = (x - y) * 0.7071 / dpr;
var du = ((u / cell) % 1 + 1) % 1 - 0.5, dv = ((v / cell) % 1 + 1) % 1 - 0.5;
var r = Math.hypot(du, dv) * cell, R = Math.sqrt(ink) * cell * 0.58;
var dot = clamp((R - r) / 0.7 + 0.5, 0, 1);                       // anti-aliased edge
var weight = 0.3 + 0.36 * (1 - Math.abs(ink - 0.5) * 2) + 0.24 * (1 - edge);
var d = ink * (1 - weight) + dot * weight;                         // dots weigh most in mid-tones and at the edges
```

Paint `d` as alpha in the ink colour, × 0.86.

## 5. It draws itself

Each pixel gets a turn: `0.5 · (1 − d) + 0.32 · noise(u/46, v/2.6) + 0.18 · noise(x/90, y/90)`. Darkest first, in long diagonal strokes, like the shading of a drawing. Over 1.6 s with an ease-out, a pixel fades in over 0.14 of the range once its turn comes. Repaint at 30 fps (every other frame): it looks the same and frees the thread. `prefers-reduced-motion`: paint it finished.

## Checks

- Try a plain-backdrop photo, one with a busy room behind, one with white clothes on white, and a bald head on a light grey wall.
- Every face the same size and height across a set.
- The image needs CORS (`crossorigin="anonymous"`) to be read; uploads go through `URL.createObjectURL`.
- Before/after: the photo framed with the very same transform as the ink, so they meet edge to edge at the handle.
