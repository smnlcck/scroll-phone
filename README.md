# scroll-phone

This is a standalone homepage section for simonalcock.ie: a clay-style phone that stays fixed in the middle of the screen and moves through four screens as you scroll. It's one `index.html` file with no build step, no dependencies and no images, because the screens are drawn in HTML and CSS.

It's inspired by the "From sentence to keeper" section of the rbp-ai-app-template, restyled for the Simon Alcock design system (monochrome, set in Inter) and rewritten around a design process.

## What it does

- **The phone holds still.** It stays centred while the section scrolls by, one screen height per step.
- **Four steps.** For each one, the step text on the left, the phone screen and the floating card on the right fade in together:
  1. **Start with the brief.** The brief types itself out and the tags light up.
  2. **Explore directions.** Wireframe directions appear one at a time, and a progress bar and counter fill up.
  3. **The review pass.** The mockup settles into place and a "Passed review" panel slides up from the bottom.
  4. **Straight into build.** A grid of nine handed-off screens fills in.
- **Linked to scrolling.** Every animation inside a screen follows the scroll position, so scrolling back up plays it in reverse.
- **Progress bar.** The four-part bar under the phone fills as you scroll, and clicking a part jumps to that step.
- **Narrow screens.** Below 900px, the step text sits above the phone and the side cards are hidden.
- **Reduced motion.** `prefers-reduced-motion` is respected: there are no fades or blinking caret, and screens switch instantly.

## Editing

- **Copy:** each step's text is in the `<ol class="sp-steps">` list, and the side cards are in `.sp-callouts`.
- **Screens:** the four phone screens are the `.sp-screen` blocks. The brief text that types out is set in the `data-type` attribute. The handoff thumbnails are in the `thumbs` array in the script.
- **Scroll length:** `--sp-steps` sets how many screen heights the section scrolls. If you add a step, add a matching `.sp-step`, `.sp-screen`, `.sp-callout` and progress button, and update `STEPS` in the script.
- **Font:** the heading uses `--sp-heading-font`. On the combined simonalcock.com site, set it to `'EudoxusSans', var(--sa-font)`.
- **Clay look:** the phone body's colour and shading come from `--clay` and `--clay-shadow`.

The `.demo-spacer` at the bottom is only there so the demo page can scroll past the component.
