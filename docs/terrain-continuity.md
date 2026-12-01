# Continuous terrain artwork

The terrain joins are repaired offline in one opaque 3072 × 2048 master. The runtime loads one WebP atlas and draws its four 1536 × 1024 frames. There is no runtime feathering, crossfade, or image reconstruction.

## Sources and regeneration

- Master: `art/source/terrain-continuity/master.png`
- Runtime: `public/assets/redesign/terrain-continuous.webp`
- Provenance, source hashes, frame rectangles and budgets: `art/terrain-continuity-manifest.json`
- Five generated repair sources: `art/source/terrain-continuity/`
- Reference crops and generation prompts: `art/references/terrain-continuity/` and `art/prompts/terrain-continuity/`

Run `node --import tsx scripts/pack-continuous-terrain.ts` to reconstruct and encode the atlas from the saved repair sources. It uses offline screened Poisson reconstruction within the central 128-pixel strips. Water-only color discontinuities at the original axes are corrected using adjacent gradients. Pixels outside that cross remain identical to the original source (89.84375% of the map). Map geometry and collision configuration are unchanged.

Run `node --import tsx scripts/check-continuous-terrain.ts` or `npm run assets:check` to verify dimensions, runtime hash, exact reconstruction of the master from the four source cuts, unchanged pixels outside the cross, texture budget and download budget.

## Measured budgets

| Metric | Before | After |
| --- | ---: | ---: |
| Terrain download | 3,751,522 B | 3,264,736 B |
| Terrain RGBA texture allocation | 24 MiB | 24 MiB |
| Terrain image objects | 16 | 4 |

The unchanged fallback image adds 6 MiB and one image object to both versions. Runtime terrain resolution is unchanged. The atlas is encoded as one image so neighboring frames share the same decoded pixel source.

## Local validation, 2026-11-26

- TypeScript checks, asset checks and an isolated Vite production build passed. Vite retained its existing large Phaser chunk warning.
- Chrome WebGL rendered the actual production terrain helper at five join locations (north, south, west, east and the central crossing). Rendering the atlas as one image versus four frames produced zero differing RGBA channels at every location. An old-versus-new positive control produced 869,161 differing channels, confirming the capture was not blank.
- Visual inspection covered all five locations. No browser errors occurred in the final run. The tested GPU supported 16,384-pixel textures; the atlas width is 3,072 pixels.
- Evidence: `output/terrain-continuity-qa/pixel-render-proof.json`, `final-before-after.jpg`, and `final-{north,south,west,east,cross}.jpg`.
- The zero-difference result concerns whole-atlas versus split-frame rendering, not original versus repaired artwork. This is not a full multiplayer FPS/load benchmark or a test of all GPUs and zoom levels.

The local implementation was validated without changing production data or deploying the shared working tree.
