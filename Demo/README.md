# Custom Hornet Skin — Demo (10 sprites)

First playable-look demo of a custom Hornet skin for Hollow Knight: Silksong.
**Do not install yet** — this is a preview for approval before the full set is edited.

## The skin spec (from the reference image)

1. **Cream fur trim** — a fluffy cream strip at the collar/neckline of the cloak
2. **Cream fur trim** — matching strip along the bottom hem of the skirt
3. **Pink blush** — soft pink patch on the white mask, on the outer side of each eye
4. **Rounder eyes** — black eye holes made slightly rounder/more circular
5. Everything else (dark red cloak, white mask, silver needle, black limbs) stays stock

## Demo contents

- `comparison.png` — all 10 frames, stock vs edited, side by side
- `sprites/` — the 10 edited individual PNGs (original sprite names)

Demo frames: `idle0002`, `idle0003`, `idle0005`, `idle_to_point0002`,
`idle_to_point0005`, `idle_to_point0007`, `to_idle0001`, `look_down0001`,
`soft_land0001`, `evade0001`

## How they were made

Each sprite is AI-edited frame by frame, then mechanically cleaned:
nearest-neighbor upscale, edit, downscale back to the exact original canvas size,
background removal constrained to the original sprite silhouette, AI-debris
filtering, and palette snapping to the sprite's own colors plus the fur-cream and
blush-pink reference colors. Poses, needles, and canvas dimensions are preserved;
only the styled regions change.

## Known demo limitations

- 2-3 frames (e.g. `idle_to_point0005`) show slight needle/limb drift from the
  AI edit — can be re-rolled or hand-corrected in the full pass.
- The stock `Sprite Sheets/Hornet Cln/atlas0.tsv` has a few misaligned rows
  (confirmed: `idle0000`, `turn0000`, `turn0001`, `idle_to_point0000`); the full
  run will use silhouette-region matching to recover those frames.
- Full set covers the ~116 sprites in `Hornet Cln` plus `Knight` gameplay pages.

## Next step

On approval, the same pipeline runs over all Hornet gameplay atlases and the
result ships as both individual sprite files (Patchwork-style) and re-composited
atlas pages at the original coordinates.
