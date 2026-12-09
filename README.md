# AccessRead

**A reading studio that adapts text to the reader — not the other way round.**

Paste any text and AccessRead re-renders it so it is genuinely easier to read:
dyslexia-friendly typefaces and spacing, a line-focus mode that keeps your place,
one-click large print, read-aloud with sentence highlighting, and an honest
reading-level estimate for the text you pasted.

Built for **Hack4Service: AcessHack** (accessibility & inclusion).

🔗 **Live demo:** https://rongt9161-oss.github.io/acesshack-accessread/

## Why

Dense text is a barrier. A student with dyslexia facing a textbook page, an adult
with ADHD losing their place in a long letter, a low-vision reader squinting at a
contract — the words are the same, but the *rendering* decides whether they get in.
Most "reader modes" strip formatting and stop there. AccessRead treats readability
as something the reader should control.

## Features

- **Readable type, your way** — Atkinson Hyperlegible and Lexend typefaces (both
  designed for legibility), plus controls for text size, letter spacing, word
  spacing and line spacing.
- **Line focus** — dims everything except one paragraph so your eyes never lose
  their place. Click a paragraph or use ↑ / ↓ keys.
- **Read aloud** — uses the browser's built-in speech synthesis: free, no upload,
  works offline. The sentence being spoken is highlighted. Speed control included.
- **Large print** — one click switches to a big, short-line reading view.
- **Reading-level estimate** — word count, reading time, average sentence length and
  a Flesch-based difficulty label that tells you *before* you start whether a text
  is dense, and suggests a strategy when it is.
- **Themes** — soft paper, low-glare cream, high contrast, and dark.
- **Private by design** — there is no backend. Your text never leaves the device;
  settings and text are stored only in the browser's local storage.

## Tech

A single self-contained `index.html` (HTML + CSS + vanilla JavaScript), hosted on
GitHub Pages. No build step, no dependencies, no tracking. Fonts (Atkinson
Hyperlegible, Lexend) load from Google Fonts with system fallbacks, so the page
still works fully offline once cached.

## Honest limitations

- The reading-level score is a formula-based estimate, not a diagnosis.
- Read-aloud voices vary by browser and device.
- Settings live on one device/browser and do not sync.

## Credits

- Typefaces: [Atkinson Hyperlegible](https://brailleinstitute.org/freefont) (Braille Institute)
  and [Lexend](https://www.lexend.com/) — both open-licensed.
- Built with AI assistance (Muse), credited openly per the hackathon rules.
- Reading-level estimate: Flesch Reading Ease / Flesch–Kincaid grade formulas (public domain).
