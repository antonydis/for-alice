# For Alice ♡

An interactive, mobile-first diary of shared memories made for Alice by Antony. What began as a letter for our first month together is now a growing little art gallery.

**Live website:** https://antonydis.github.io/for-alice/

## The experience

1. **The envelope.** A soft pink envelope addressed to Alice. Tap **Begin ♡** to open it; the envelope fades into the next scene without an empty letter screen.
2. **The first encounter.** Two illustrated capybaras in blue and violet knitwear approach each other and share a little kiss.
3. **The gallery.** The opening artwork reads *Our little gallery — Here is our diary of moments together.* Tap **Start our diary** to begin. Each subsequent painting is a watercolor illustration, with the capybaras walking together between frames.
4. **The ending.** A mountain-sunset illustration looking toward a future trip to Brazil, followed by a short English message and a Spanish-Chinese sign-off.

### The eight paintings (in order)

1. Football at the stadium
2. Autumn hiking
3. Cinema
4. Ramen and Chinese desserts
5. Birthday with arepas and empanadas
6. Dancing together
7. Coaticook observation tower
8. Decorating the Christmas tree together

No location labels or dedication captions appear on the individual paintings; the memories speak through the artwork.

## Navigation

- **Keep walking →** advances to the next painting.
- **←** goes to the previous painting. The capybaras turn around and walk left to retrace their steps; from the first painting, this returns to the gallery's opening card. **Keep walking →** uses the original rightward movement. Both directions reuse the same sprite sheet.
- **Home icon** at the top right of the gallery returns to the original sealed envelope and lets visitors replay the opening animation.
- At the ending, **← Back to gallery** returns to the last painting and **⌂ Start over** returns to the envelope.
- Keyboard left/right arrows navigate the gallery; left arrow also returns from the ending to the last painting.

The layout works on mobile and desktop and honors reduced-motion preferences.

## Project structure

| File or folder | Purpose |
| --- | --- |
| `index.html` | Four views: envelope, meeting, gallery and ending; navigation controls and final text |
| `styles.css` | Responsive layouts, envelope, museum, animations, accessible focus states and navigation |
| `app.js` | Gallery sequence, scene transitions, home/back navigation and artwork loading |
| `assets/` | Original watercolor postcards, transparent capybara characters, walking sprite and ending image |

All illustrations used in the gallery are local WebP files inside `assets/`; the ending uses `assets/ending-option-2.webp`. JavaScript also contains earlier SVG drawing helpers that are no longer the primary gallery art.

## Adding memories

1. Export the new illustration in WebP format and put it under `assets/` (for example, `assets/new-memory.webp`).
2. Add its filename stem (`new-memory`) to the `memories` array in `app.js` at the desired chronological position.
3. Add a matching accessible description to the `descriptions` array, keeping both arrays in the same order.

The count, progress dots, and next/back navigation adapt automatically to the number of memories. To change the closing note, edit the `ending-copy` section in `index.html`.

## Deployment and privacy

This is a static HTML/CSS/JavaScript website with no build system, accounts, analytics, music, or backend. GitHub Pages deploys from **main** → **/(root)**. Updates to `main` are published automatically.

The current GitHub Pages site is public. Avoid uploading private information or photos you do not wish to make public.
