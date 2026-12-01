# Product demo videos from HTML mockups

Screen-recording a real app for a demo is slow and fragile: test data looks like test data, a notification pops up mid-take, and one UI change makes the whole video stale. Instead, have an AI agent build the demo as static HTML frames that look exactly like your app, filled with believable data, and record or animate those.

## Before anything: pick the message

A pixel-perfect demo can still leave a viewer with no idea what the product is for. That happens when the video shows features instead of a tension.

Write three lines before you build a single frame:

- Problem: what hurts today, in the viewer's words. This is the opening scene.
- Solution: what the product does about it.
- Shift: "from X to Y", the one line a viewer would repeat. This is the closing scene.

Show nothing the product cannot actually do today.

## The recipe

1. Copy from the real codebase, not from memory. Take the app's CSS variables verbatim (colors, radii), mirror the real component markup for headers, cards and badges, and load the app's actual font. Leave a comment naming the source file of each block.
2. Use the real logo file by relative path instead of re-exporting it, so it can never drift.
3. Write meaningful mock data. No lorem ipsum, no "Test User 1". Realistic names from varied backgrounds, plausible numbers ($13,200, not $1,000), and the same client or deal reappearing across frames so they tell one story.
4. One HTML file per format, at a fixed size: 390x844 for mobile and vertical promos, 1920x1080 for desktop and webinars. Do not try to make one responsive file do both.
5. Wrap the fixed canvas in a scale-to-fit viewport. A 1920x1080 canvas with overflow hidden gets silently clipped in any smaller window, usually exactly where the subtitles are. A centered 100vw/100vh container plus `transform: scale(Math.min(innerWidth/W, innerHeight/H))` on load and resize fixes it.
6. Keep each file self-contained: inline styles, no build step, no JS dependencies beyond a font link and the scale script.
7. Optional: make it play itself. Put every scene in one file as absolutely positioned `.scene` divs and drive them with CSS keyframes on one shared duration variable, so each scene's timing is a percentage of the whole. It can then be screen-recorded in one take, and you can seek it for review with a negative `animation-delay`.
8. Subtitles only, no voiceover, unless asked. Burn the subtitle text into the scenes instead of keeping a separate transcript that drifts. The only companion note worth keeping: a music mood and BPM, and which scene carries the energy peak.
9. Name files by purpose (`promo-reel.html`, `webinar-cuts-mobile.html`), not `frame1.html`.

## Prompt

```text
Build a demo video for <product> as static HTML frames that look identical to the real app.

Message: Problem: <...>. Solution: <...>. Shift: from <X> to <Y>. Open on the problem, close on the shift line.

Copy the design tokens, component markup and font from the real code in <repo path>; use the real logo by relative path. Realistic mock data that tells one consistent story. Format: <390x844 vertical | 1920x1080>, fixed canvas inside a scale-to-fit viewport, one self-contained HTML file, scenes driven by CSS keyframes on one shared duration, 30 to 60 seconds total. Subtitles burned in, no voiceover. End with a one-line music mood and BPM suggestion.
```

## Done when

- [ ] One message, with the problem on screen before the product name
- [ ] The shift line is on screen
- [ ] No claim beyond what the product does today
- [ ] Tokens and fonts copied from the real app, logo by relative path
- [ ] Realistic names and plausible numbers
- [ ] Correct fixed size per format, checked in a window that is not that size
- [ ] Subtitles in the HTML, file opens with nothing missing

---

From how we work at [Trood](https://trood.com).
