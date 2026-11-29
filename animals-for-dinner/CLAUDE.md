# Animals for dinner — project handoff

## What this is
New project, started 2026-11-28. Concept not written down yet; fill this in once it is.

## Hosting
- Repo: github.com/mariodcunha/mariodcunha.github.io (GitHub Pages, branch master)
- Folder: /animals-for-dinner/ (lowercase-hyphen: no %20 in URLs, Pages is case-sensitive)
- Live URL (after push): https://mariodcunha.github.io/animals-for-dinner/
- The local checkout is sparse; this folder was added with `git sparse-checkout add animals-for-dinner`.

## Files
animals-for-dinner/
  index.html   ← the whole page (HTML/CSS/JS in one file)
  favicon.svg  ← the fish silhouette (art/fish.svg path) in the site favicon's pink #FF008A,
                 transparent background (apple-touch-icon still points at the site root's)
  art/         ← animal silhouettes exported from Figma (Mini-Projects file, frame "Instagram story - 4")
                 goat.png is cropped out of a sprite; crocodile and bat each have a tiny eye overlay
  CLAUDE.md    ← this file

## How the page works
- Title "Animals for dinner" in Londrina Solid (Google Fonts, weight 900), centred above the grid.
- Phones (≤600px): #board has 20px padding on every side.
- Colors: never pure #000 / #fff. Title is dark warm grey #45403B.
- Names: with a mouse (hover:hover) the name of the hovered / keyboard-focused animal shows.
  On touch (hover:none) a tap anywhere on the animals toggles #board.names = every name at once. Each animal sits in
  a .pic box sized by --w; its figcaption floats just above that box (bottom:100%), and the
  cell's top padding keeps room for it above the tallest animals.
- Layout is done by JS (layout() in index.html): whole groups are packed into rows and never
  split. Phones (<560px grid width) use 4 across = the Figma layout, with the 5 birds as an L
  (pigeon ends the reptile row, the other four fill the row below). Wider screens take the
  most columns (~140px+ each, max 10) that pack with at most one empty slot per row, e.g.
  5 across at 820px, 7 across at 1440px. Rows stretch their cells to the full width.
  Row height = natural 6:5 slot, stretched up to 40% so the page fills the screen height;
  animals grow into that height (.pic width uses container units: min(118cqw,120cqh)).
  The packer may reorder groups to fill rows; ties keep the original order.
- Each cell has data-g (its group). JS draws one SVG blob per group behind the cells:
  inset rects + bridges between same-group neighbours, a per-group blur/threshold "goo" pass
  (rounds all corners; L-shaped groups fuse), then ONE shared turbulence wave over all groups
  together, so neighbouring blobs bend the same way and interlock with an even gap.
  Wave size scales with the cell width (baseFrequency 1/(cw*2.2), scale cw*0.48; gap = 2*pad).
- Rule: no animal may touch or cross its blob's edge. draw() sets --safe = pad + 0.1*waveScale + 3px,
  used as .art side/bottom padding and the minimum cell top padding. Checked by rasterising the
  blobs and the animals in the browser: every animal stays ≥3px inside at 375/600/820/1100/1440px.
  If the wave, gap or animal sizes change, re-run that check (scripts were in the session
  scratchpad: check.js / sweep.js).
- Group colors live in :root (--fish, --shells, --octopus, --crustacean, --reptile, --bird,
  --deer, --swine, --herd, --cattle). Seafood is kept in blues, reptiles in swampy green.
- Local preview: macOS blocks the dev server from reading ~/Downloads, so copy the folder
  to the scratchpad and serve that (launch.json entry "animals-for-dinner").

## Working rules
- Edit locally; commit/push only when Mario says so.
