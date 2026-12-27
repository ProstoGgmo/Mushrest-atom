# Atom / Mushrest — Devlog & Changelog (2026-12-25 to 2026-12-27)

## Mushrest v0.4.1-alpha — 2026-12-27

Yesterday (2026-12-26) I took a rest day even though a major update was
supposed to go out, so today's release makes up for that debt — making
**Mushrest v0.4.1-alpha** a bigger update than usual.

Also starting today, I published the full **source code together with the
engine** to this repository instead of only uploading executables like on
previous days. The codebase is protected under a **3.0 license**.

---

### Modern `wgpu` Renderer & Main Menu (2026-12-27)
- Overhauled `atom-wgpu` with a multi-pass PBR pipeline: per-material shading
  (terrain, rock, bark, needles, shrubs, grass, emissive), texel-snapped
  2048x2048 soft PCF shadows, procedural bump normals, foliage subsurface
  scattering, wind gusts, layered self-shadowed clouds, height-based valley
  mist, half-res contact SSAO, 32-step screen-space god rays, separable
  Gaussian bloom, FXAA, and AgX-style tonemapping.
- Added WGSL validation tests via `naga` (`tests::all_wgsl_shaders_are_valid`).
- Fixed the `shadow_map` read/write hazard with a dedicated `shadow_pl` layout
  and switched Windows to the DX12 backend to avoid the `amdvlk64.dll` crash
  (`0xc0000005`).
- Tuned both `atom-wgpu` and `forest.rs` to a warm golden-hour palette inspired
  by Firewatch.
- Added a dedicated Main Menu scene in `atom-wgpu` featuring a cozy pine
  treehouse with flickering emissive windows and lantern under an eternal
  shimmering sunset, plain white Arial Black Bold text (`ATOM`, `PLAY`, `QUIT`)
  on the left, and direct launch into `forest.exe` via `ATOM_SKIP_MENU=1`.

### Axes, Tree Felling & Gameplay Fixes (2026-12-27)
- Redesigned both held axes to be distinct and detailed: the **Forest Axe** is
  now a curved hickory bearded hatchet with a stitched leather grip, and the
  **Heavy Axe** is a double-bitted dark walnut splitting axe with brass fittings
  and gold inlay. Updated the inventory axe icon.
- Added multi-hit tree felling (5 hits with Forest Axe, 3 hits with Heavy Axe).
- Replaced auto-splitting with manual chopping of fallen trunks into **6**
  individual `Big Log` segments (3 hits each with Heavy Axe, $8 each / 3 for
  $64), merging contiguous unchopped segments seamlessly with no gaps.
- Fixed falling-tree animation so the stump renders immediately on frame 1 at
  the exact cut height and only the upper section above the cut
  (`clip_tree_mesh_above`) pivots and falls.
- Increased `BRANCH_PICKUP_REACH` (`1.7` -> `2.3` m), prioritized `Branch` and
  `BigLog` pickups over `FallenTrunk`, and scattered felled branches outward
  to both sides outside the trunk and Big Log pickup zone.
- Added an `F3+H` toggle for 3D debug hitboxes (player, standing trees,
  stumps, rocks, fallen trunks, branches, and Big Logs).
- Improved stumbles (`sprint_collision`) with a real forward velocity impulse,
  hop arc, low-obstacle clearance, and sideways deflection off tall trunks.
- Exported side-by-side builds: `mushrest.exe` (pre-fix) and
  `mushrest_fiksed.exe` (post-fix).

---

## Previous Update — 2026-12-25

### Rendering, Controls, and Collisions
- Set the demo seed to `179757` so a generated meadow is close to spawn; `Ctrl`
  now runs.
- Removed flat sun-ray meshes and refined warm lighting, projected shadows, and
  procedural ground, grass, rock, and bark textures.
- Made player obstacle checks height-aware with vertical extents derived from
  rendered tree, log, rock, cabin-wall, door, and bed geometry.

### Rare Meadows
- Added rare, seed-determined meadow clearings with softer terrain, brighter
  ground tint, fewer trees/rocks/shrubs, and denser, taller grass.

### Inventory
- Added a `Tab`-toggle inventory panel showing the equipped axe, branches, and
  harvested mushrooms; gameplay pauses while open.

### Jumping and Tree Grabs
- Added a higher jump with gravity and ground contact (`Space`).
- Left click near a standing tree during the wider jump-apex window grabs the
  trunk; `W`/`S` climbs/descends and `Space` lets go.
- Sprinting into a tree while airborne also catches the trunk; ground-level
  sprint collisions cause a stumble.
- Added on-screen control hints and documented controls in the README.

### Forest Rendering and Falling Trees
- Improved forest material lighting with a rough GGX specular response and
  Fresnel reflections while keeping the warm sunset palette.
- Added view-frustum culling for forest chunks, the cabin, and the falling tree.
- Falling trees pause when outside camera view and resume from the same pose.
- Reused falling-tree mesh buffers during animation and limited collision
  checks to nearby trees.

### Forest Interactions & Engine Foundation
- Added seed-based mushrooms, fallen logs, and a timber cabin with a door and
  interior bed, plus obstacle collisions, axe swings, tree felling, and
  collectible branches.
- Atom is a Rust engine workspace with a procedural seed-based forest demo;
  Atmo is a separate dynamic library supplying sunset lighting, ambient light,
  and fog parameters.

# Devlog — December 25, 2026

Hi! **Starting December 25, 2026**, I'm officially keeping this devlog to track the development of **Mushrest** (powered by the **Atom** engine). Every day, I'll post here about what I got done that day.

## Development Schedule

- **Saturday** — major release development
- **Sunday** — changelog planning & idea gathering
- **Monday** — patch
- **Tuesday** — changelog review & edits
- **Wednesday** — patch
- **Thursday** — patch
- **Friday** — final changelog prep before the major release

---

*Next up: **Beta 0.1.0** drops next Saturday (January 2, 2027)!*


