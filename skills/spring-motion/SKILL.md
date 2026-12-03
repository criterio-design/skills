---
name: spring-motion
description: "Springy motion that settles instead of easing: a hand-stepped damped spring for interactive shapes, and a spring sampled into a GSAP CustomEase for text reveals. Use when motion should feel bouncy, liquid or physical, for text that rises line by line, word by word or letter by letter, or for a surface that reshapes between states."
---

# Spring motion

A stock ease ends the same way every time. A spring overshoots a little and settles, and when it is interrupted it carries its speed into the next target. Use the project's Motion area for durations where it has decided them.

## 1. A spring stepped by hand (interactive)

For anything the pointer drives: a menu shell that reshapes between panels, a highlight that slides between items.

```js
// stiffness k and damping c per unit mass. Critical damping is 2 * sqrt(k); below it, it overshoots.
function Spring(k, c) { this.x = 0; this.v = 0; this.to = 0; this.k = k; this.c = c; }
Spring.prototype.step = function (dt) {
  this.v += (-this.k * (this.x - this.to) - this.c * this.v) * dt;
  this.x += this.v * dt;
};
Spring.prototype.done = function () { return Math.abs(this.x - this.to) < 0.1 && Math.abs(this.v) < 0.1; };
Spring.prototype.jump = function (v) { this.x = this.to = v; this.v = 0; };
```

Step every spring in one `requestAnimationFrame` loop with `dt` clamped (≤ 1/30 s), and stop the loop when all are `done()`.

Tested values:
- **A shape (width, height)**: k 340, c 30. Just under critical (36.9): one soft overshoot.
- **Its corner radius**: same k, c + 6, so the corners do not wobble.
- **A liquid highlight**: four edges, each its own spring. The edge in front leads (k 600, c 44), the one behind follows (k 230, c 28), so it stretches on the way and settles round.
- Changing panels moves the same surface to new targets; it never closes one and opens the next.
- `prefers-reduced-motion`: `jump()` to the target.

## 2. A spring as an ease (GSAP text reveals)

Needs GSAP 3.13+ with SplitText and CustomEase (all free).

```js
function springPath(damping, speed) {           // damping 1 = no bounce, lower = more
  var steps = 90, w = speed * Math.sqrt(Math.max(1e-6, 1 - damping * damping)), d = 'M0,0';
  for (var i = 1; i <= steps; i++) {
    var t = i / steps;
    var v = i === steps ? 1 : 1 - Math.exp(-damping * speed * t) * (Math.cos(w * t) + (damping * speed / w) * Math.sin(w * t));
    d += ' L' + t.toFixed(4) + ',' + v.toFixed(4);
  }
  return d;
}
CustomEase.create('spring',    springPath(0.62, 11)); // one small overshoot
CustomEase.create('springOut', springPath(0.5, 12));  // default for rising text
CustomEase.create('bouncy',    springPath(0.34, 14)); // visible bounces, for pop
```

| Reveal | Split | Mask | From | Duration | Stagger | Ease |
|---|---|---|---|---|---|---|
| lines | lines | lines | yPercent 130, rotate 2.5°, origin 0% 100% | 1.05 s | 0.075 | springOut |
| words | lines, words | lines | yPercent 130 | 0.9 s | 0.045 | springOut |
| chars | lines, words, chars | lines | yPercent 130 | 1.1 s | 0.028 | springOut |
| pop | words, chars | none | scaleX 0.5, scaleY 0, origin 50% 100% | 0.8 s | 0.07 | bouncy |

The details that make it work:
- **Do not clip with `overflow: hidden`**: it cuts the overshoot off flat and kills the bounce. Clip the line mask with `clip-path: inset(-0.14em 0 -0.16em)` and widen it with negative margin plus equal padding (`margin: -0.22em -0.12em 0; padding: 0.22em 0.12em 0`) so it has room above and for descenders without moving the text.
- **No flash**: `[data-spring-text] { visibility: hidden }` until the split is done, then visible. Visible at once under reduced motion.
- **Wait for the font** (`document.fonts.ready`) before splitting: lines are measured.
- `autoSplit: true` and return the tween from `onSplit`, so a resize re-splits and keeps progress.
- Play once, when 20 % of the block is in view (IntersectionObserver), then unobserve.
- No replay button in a finished piece.

## 3. Letters that roll on hover (buttons)

No library. Each character is a span with a copy of itself drawn below by `text-shadow`; on hover they all slide up one line, each a hair later.

```css
.btn [data-chars] { overflow: hidden; display: inline-block; position: relative; }
.btn [data-chars] span {
  display: inline-block; position: relative;
  text-shadow: 0 1.3em currentColor;
  transform: translateY(0) rotate(0.001deg);
  transition: transform .6s cubic-bezier(.625,.05,0,1);
}
.btn:hover [data-chars] span { transform: translateY(-1.3em) rotate(0.001deg); }
.btn__bg { inset: 0; transition: inset .6s cubic-bezier(.625,.05,0,1); }
.btn:hover .btn__bg { inset: .125em; }          /* the fill draws in a little */
```

Split with a script giving each span `transition-delay: index * 0.01s`; spaces get `white-space: pre`. Keep the button's accessible name on the button (`aria-label`) and hide the spans from assistive tech.

## 4. Smooth scroll

With Lenis, keep it light: a smooth that "costs" to scroll feels broken. Start it only after any loader has finished.
