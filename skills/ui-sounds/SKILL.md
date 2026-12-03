---
name: ui-sounds
description: Small interface sounds synthesised with the Web Audio API, no audio files. Use when a component should sound like the object it is (a drawer, paper, a switch, a menu opening), or when someone asks for "sonidito", clicks, ticks or feedback sounds.
---

# UI sounds with Web Audio

Sounds made on the spot with oscillators and filtered noise. No files to load, tiny, and tunable per brand. Used in a morphing navbar (ticks and a pop), a card catalog (paper flick and tap) and a stepped form (tabs, errors, sent).

## Rules

1. **Nothing plays before the page is touched.** Browsers block audio until a user gesture. Create the `AudioContext` lazily on the first `pointerdown` or `keydown`, and `resume()` it if suspended. Autoplay stays silent until then: that is correct, not a bug.
2. **Opt-in per component**: an attribute turns it on (`data-x-sound`, optionally with a volume, `data-x-sound="0.6"`). Off by default for a component dropped into someone else's site.
3. **Quiet.** Peak gains between 0.018 and 0.05. If you can hear it over music, it is too loud.
4. **Short.** 40 to 140 ms for feedback; up to 0.5 s only for a success.
5. **Throttle repeats.** A sweep across items is one patter, not a buzz: ignore a tick within 40 ms of the last one (120 ms for hovers).
6. **Silent with `prefers-reduced-motion: reduce`** when the sound accompanies motion, and always when no `AudioContext` exists.
7. **Sound like the thing.** Paper is noise, a tap is low and short, a nod goes up, an error goes down, a success is a rising arpeggio. Add a little random variation (pitch, gain ±25 %) to things that repeat, so it does not feel mechanical.

## The base

```js
function makeSound(enabled, volume) {
  var ctx = null, touched = false, last = 0, noise = null;
  if (!enabled) return function () {};
  volume = volume || 1;
  ['pointerdown', 'keydown'].forEach(function (ev) {
    window.addEventListener(ev, function () { touched = true; audio(); }, { capture: true, once: true });
  });
  function audio() {
    if (!touched) return null;
    if (!ctx) {
      var AC = window.AudioContext || window.webkitAudioContext;
      if (!AC) return null;
      ctx = new AC();
      noise = ctx.createBuffer(1, ctx.sampleRate * 0.25, ctx.sampleRate);
      var d = noise.getChannelData(0);
      for (var i = 0; i < d.length; i++) d[i] = Math.random() * 2 - 1;
    }
    if (ctx.state === 'suspended') ctx.resume();
    return ctx.state === 'running' ? ctx : null;
  }
  // One soft note: quick attack, exponential decay.
  function note(a, freq, at, dur, vol, type, toFreq) {
    var o = a.createOscillator(), g = a.createGain(), f = a.createBiquadFilter();
    o.type = type || 'sine';
    o.frequency.setValueAtTime(freq, at);
    if (toFreq) o.frequency.exponentialRampToValueAtTime(toFreq, at + dur);
    f.type = 'lowpass'; f.frequency.value = 2600;           // takes the edge off
    g.gain.setValueAtTime(0.0001, at);
    g.gain.exponentialRampToValueAtTime(vol * volume, at + 0.004);
    g.gain.exponentialRampToValueAtTime(0.0001, at + dur);
    o.connect(f).connect(g).connect(a.destination);
    o.start(at); o.stop(at + dur + 0.02);
  }
  // A burst of filtered noise: paper, air, a tap.
  function burst(a, at, type, freq, q, peak, len) {
    var s = a.createBufferSource(), f = a.createBiquadFilter(), g = a.createGain();
    s.buffer = noise; f.type = type; f.frequency.value = freq; f.Q.value = q;
    g.gain.setValueAtTime(0.0001, at);
    g.gain.exponentialRampToValueAtTime(peak * volume, at + 0.004);
    g.gain.exponentialRampToValueAtTime(0.0001, at + len);
    s.connect(f).connect(g).connect(a.destination);
    s.start(at, Math.random() * 0.1, len + 0.02);
  }
  return function play(kind) {
    var a = audio(); if (!a) return;
    if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;
    var t = a.currentTime + 0.01;
    if (kind === 'tick' || kind === 'hover') { if (t - last < (kind === 'hover' ? 0.12 : 0.04)) return; last = t; }
    if (kind === 'tick') note(a, 1400, t, 0.05, 0.03, 'sine', 980);
    else if (kind === 'pop') note(a, 260, t, 0.12, 0.045, 'sine', 520);
    else if (kind === 'hover') note(a, 1760, t, 0.05, 0.018, 'triangle');
    else if (kind === 'nope') { note(a, 220, t, 0.12, 0.05, 'triangle'); note(a, 196, t + 0.06, 0.14, 0.04, 'triangle'); }
    else if (kind === 'sent') [1046.5, 1318.5, 1568, 2093].forEach(function (f, i) { note(a, f, t + i * 0.07, 0.5, 0.032); });
    else if (kind === 'paper') burst(a, t, 'bandpass', 2200 + Math.random() * 1400, 0.8, 0.3, 0.07);
    // …add the rest from the table below the same way.
  };
}
```

## Recipes (tested on real pieces)

| Kind | What it is | Recipe |
|---|---|---|
| tick | highlight moving between items | sine 1400 → 980 Hz, 50 ms, 0.03 |
| pop | a panel opening | sine 260 → 520 Hz, 120 ms, 0.045 |
| hover | pointer over a control | triangle 1760 Hz, 50 ms, 0.018 |
| tab | changing tab or going back | triangle 660 Hz, 90 ms, 0.04 |
| step | moving forward | sine C6 1046.5 Hz 220 ms, then E6 1318.5 Hz 70 ms later, 0.035–0.04 |
| nope | can't go on (invalid) | triangle 220 Hz then 196 Hz 60 ms later, 0.04–0.05 |
| sent | success | C6 E6 G6 C7 (1046.5, 1318.5, 1568, 2093), 70 ms apart, 500 ms each, 0.032 |
| nod | "mm-hm", a yes | 587.3 Hz 90 ms, then 784 Hz 140 ms, 0.03 |
| layers | sheets settling | triangle 1174.7, 987.8, 784 Hz, 45 ms apart, 70 ms, 0.022 |
| paper | a card flicking | bandpass noise 2200–3600 Hz (random), Q 0.8, 70 ms, 0.3 × volume |
| land | a card landing | lowpass noise 520 Hz (falling) or 700 Hz (rising), Q 0.7, 50 ms, 0.1–0.2 × volume; time it to the moment the motion lands |
| pen | paper then a pen tick | 120 ms of noise fading as (1 − i/len)², bandpass 3200 Hz, Q 0.9, gain 0.05; then triangle 1568 Hz 60 ms |

Schedule sounds on the audio clock (`ctx.currentTime + delay`) so they land with the animation, not on `setTimeout`.
