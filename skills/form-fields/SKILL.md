---
name: form-fields
description: Form fields with every state resolved (rest, hover, focus, filled, autofill, error, disabled) and errors that speak precisely and kindly. Use when building or reviewing any form, input, select, textarea, checkbox or multi-step form.
---

# Form fields, every state resolved

A field is finished when every case behaves, not when the focused state looks good. This is the model behind a rising-label field: the label lives inside the box, at rest only the placeholder shows, on focus the placeholder steps down and a small label rises in above it.

Take type, colour and radius from the project's criterio.md; the behaviour below is what matters.

## One number drives the label

The box carries `--up`: 0 at rest, 1 when focused, filled or autofilled. Label and text read it; hover, error and disabled never touch it.

```css
.field_box { --up: 0; }
.field_box:focus-within,
.field_box:not(:has(.field_control:placeholder-shown)):not(:has(option[value=""]:checked)),
.field_box:has(.field_control:autofill),
.field_box:has(.field_control:-webkit-autofill),
[data-field-example] > .field_box { --up: 1; }

.field_label {
  opacity: var(--up);
  transform: translateY(calc((1 - var(--up)) * 0.3125rem));
  filter: blur(calc((1 - var(--up)) * 2px));
  transition: opacity .2s ease, transform .2s ease, filter .2s ease;            /* out: quick, it only clears the way */
}
.field_box:focus-within .field_label,
.field_box:not(:has(.field_control:placeholder-shown)) .field_label {
  transition: opacity .315s ease .04s, transform .45s cubic-bezier(.22,1,.36,1) .04s, filter .45s cubic-bezier(.22,1,.36,1) .04s;
}
.field_control { transform: translateY(calc(var(--up) * 0.4375rem)); transition: transform .45s cubic-bezier(.22,1,.36,1); }
```

- Coming in is slower than going away (≈0.45 s in, 0.2 s out).
- Without its own placeholder, the control uses the label's text as placeholder. When the placeholder is an example ("ana@estudio.com"), the label stays up from the start.
- The label is a real `<label for>`. Clicking anywhere on the box's padding focuses the control.

## States

- **Rest**: a faint fill and a hairline (≈4 % and 7 % of the ink).
- **Hover**: slightly more of both; the placeholder darkens a step.
- **Focus**: the box lifts (solid background), a stronger hairline and a soft 4 px halo. Caret and selection in the accent.
- **Filled, not focused**: long text fades out at the right edge with a mask instead of being cut.
- **Autofill**: counts as filled, and the browser's yellow is overridden.
- **Error**: the hairline and the line under the box in the error colour; the label does not jump.
- **Disabled / read-only**: lower contrast, no hover, the value still readable.
- **Select**: a first `<option value="">` with the label's text is its placeholder; a chevron aside.
- **Textarea**: grows with its text (`field-sizing: content`, with a script fallback), and shows a count when it has `maxlength`.
- **Password**: a text button that says "Mostrar" / "Ocultar".
- **Checkbox**: the real input, a drawn box with tick and dash, the same message line under it.
- **Choice chips**: one question, several options; required means at least one.
- Required is the default and is not marked. Mark the optional ones ("Opcional").

## Errors

- **Never while typing for the first time.** Check when the person leaves the field or sends the form.
- Once a field shows an error, re-check on every keystroke, so the words follow what is typed ("Te faltan 3 caracteres") and disappear the moment it is right.
- Say exactly what is missing: the @ of an email, the domain, how many characters. A link typed without `https://` gets it added when the field is left.
- A missing required field asks for it kindly ("Tu nombre, por favor."), never "Este campo es obligatorio".
- A quiet hint can live in the same line under the box; an error takes its place.
- On submit, check everything, focus the first wrong field, and only then let it go.
- Write the messages in the language of the page, and curate every one of them.

## Multi-step forms

- Three steps at most, each a tab with a good icon and a short name. Not numbered dots joined by lines, not "1/3": both read as generated.
- Moving forward checks the current step; an invalid step stays put (and, with sound on, plays a soft "nope").
- Long values (a URL) never overflow the box on the right.
- Listen to the button's click and the Enter key yourself rather than only `submit`: sandboxed previews block form submission.
