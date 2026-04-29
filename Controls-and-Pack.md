# Controls and Pack

The bottom of the right panel. Three groups: **Atlas**, **Quality**, **Output and Pack**. Every control here affects the **next** bake — nothing happens until you click the Pack button.

## Atlas group

### Resolution

Single dropdown, options `512`, `1024`, `2048`, `4096`, `8192`, `16384`, `32768`. Default `2048`.

The output atlas is always square at this resolution. The bitmap packer respects this exactly. The xatlas packer treats it as a hint and may inflate the actual atlas by ~1.4 to 1.5× for better utilization — see [Concepts](Concepts#bitmap-vs-xatlas).

`16384` and `32768` are slow. Use them only for film or hero-asset bakes. A 32 K bake can take several minutes; the resulting PNG can be hundreds of megabytes.

### Padding (texels)

Numeric input, range 8–256. The packer reserves this many texels of empty space around every UV island. Padding stops bilinear filtering and mip generation from pulling pixels out of one island into another.

The default scales with resolution so the gap looks visually consistent at every output size:

| Resolution | Default padding |
| --- | --- |
| 1024 and below | 8 |
| 2048 | 16 |
| 4096 | 32 |
| 8192 | 64 |
| 16384 | 128 |
| 32768 | 256 |

If you reduce padding aggressively you may start seeing colour bleed between adjacent islands at high mip levels. If you increase padding aggressively you waste atlas space.

### Dilation (texels)

Numeric input, range 4–32. Default 8.

After the bake, every island's pixels are bled outward by this many texels into the empty space around it. This guards against bilinear filtering and mip generation that would otherwise pull in the empty atlas colour at island borders.

Dilation is non-optional — the only choice is how wide. A wider ring is safer at the cost of slightly more bake time.

See [Concepts](Concepts#padding-vs-dilation) for the difference between Padding and Dilation.

## Quality group

### Filter

Dropdown: **Nearest**, **Bilinear** (default), **Bicubic**.

The filter used when shells are scaled during the bake. Bilinear is a good general-purpose default. Nearest is appropriate for pixel art or data textures where you do not want any blending. Bicubic is slightly softer and slightly more expensive — use it for high-frequency colour textures where bilinear introduces visible aliasing.

This filter only affects how the source texture is sampled into the atlas. It is not a final-output filter — the engine you import the atlas into will apply its own sampling.

### Packer

Dropdown: **Bitmap** (default), **xatlas**.

Both packers produce a square atlas with the same input set. They differ in the kind of layout they find:

- **Bitmap** — fast (a few seconds at any resolution), respects the requested resolution exactly, supports 90° UV rotation. The right default for almost every project.
- **xatlas** — older C++ packer. Treats the resolution as a hint and may inflate the canvas for better utilization. Does not support rotation.

Full comparison: [Concepts](Concepts#bitmap-vs-xatlas).

### Allow 90 UV rotation

Checkbox. Available only when the packer is **Bitmap**. Auto-disabled (with a tooltip) when xatlas is selected.

When on, the bitmap packer is allowed to rotate any UV island by 90° counter-clockwise to fit it more tightly. Tangent-space normal maps are automatically re-shaded so the lighting on a rotated shell looks identical to its un-rotated form. You do not need to mark normal maps as such — the app infers tangent-space normals from the channel name.

Use this when atlas utilization matters more than visual debugging convenience. UV space looks "messier" with rotation enabled (some islands are sideways relative to others) but the bake is correct.

### World-scale priority

Checkbox. Off by default.

When on, the app pre-scales each mesh's UVs by `sqrt(3D surface area / UV area)` before packing. The effect: large meshes get proportionally more atlas texels than small meshes. Without it, every mesh is treated as equal priority — a tiny coin and a large bag end up with the same texel allocation, which makes the coin sharp and the bag blurry.

Requires every mesh in the project to use the same unit system (all centimetres, all metres, etc.). Mixing scales — one mesh modelled in millimetres, another in metres — will make the millimetre mesh dominate the atlas.

See [Concepts](Concepts#world-scale-priority) for the full explanation.

## Output and Pack group

### Output folder

Where the bake writes its results. Use the inline **…** button to pick a folder, or paste a path into the field.

The bake writes:

- One image per channel: `atlas_Albedo.png`, `atlas_Normal.png`, etc. (Extension depends on the resolved Atlas format — see below.)
- A copy of every input mesh, with its UV channel rewritten to point into the atlas. Same file format as the input by default.
- A small `.preview.webp` sidecar next to each atlas image — used by the Preview to load fast even at 8k+. Safe to delete; the Preview falls back to decoding the full atlas if missing.

Picking an output folder that contains your **input** meshes is blocked. The bake aborts with a clear message rather than overwriting your sources.

### Atlas format

Dropdown: **PNG 8-bit**, **PNG 16-bit**, **EXR 32-bit**.

This is the **floor**, not a hard pick. The app may auto-promote the format when needed:

- Tangent-space normal channels go to at least PNG 16-bit (8-bit normal maps band visibly under shading).
- 16-bit source textures promote PNG 8-bit to PNG 16-bit.
- Float source textures promote PNG to EXR 32-bit.

A project with a mix of albedo (8-bit) and normal (16-bit) can therefore ship `atlas_Albedo.png` (8-bit) and `atlas_Normal.png` (16-bit) from a single PNG-8-default selection.

### Mesh format

Dropdown: **Match input** (default), **OBJ**, **FBX**, **glTF**.

How to write the rewritten output meshes:

- **Match input** — each output mesh uses the same format as the input mesh it came from. OBJ in, OBJ out; FBX in, FBX out.
- **OBJ / FBX / glTF** — every output mesh, regardless of input format, is written in the chosen format.

OBJ output welds positions, UVs, and normals independently by value, so reimporting into Blender or any other tool produces a clean mesh with hard-edge seams preserved (instead of N split vertices per corner).

### Pack button

The big button at the bottom. Press it to run a bake with the current settings.

While a bake runs, the button shows a spinner and is disabled. Progress is visible in the status bar (thin line along the top edge) and in the preview overlay.

The text below the button reads `N assets queued | M has errors` (or similar). Errored assets show in the [Outliner](Outliner) with a red stripe; whether they are included in the bake depends on the **Ignore degenerate UV detection** preference (see [Preferences](Preferences) → Other).

## After the bake

- The status bar reports `Pack complete in N s · utilization P%` and stays that way until you start another bake.
- The Preview switches to atlas view (unless you have disabled the auto-switch in [Preferences](Preferences) → Preview).
- The output folder contains the new atlases and rewritten meshes.
- The project's "unsaved changes" mark is **not** cleared. Pack and Save are independent.
- Optionally, the app can open the output folder in your file manager once the bake finishes — see [Preferences](Preferences) → Other → Open output folder when done.

## See also

- [Concepts](Concepts) — what every setting on this page actually does to the bake.
- [Preferences](Preferences) — global settings that affect how a bake runs (degenerate-UV handling, brute-force xatlas, post-bake folder open).
- [Title Bar and Project Files](Title-Bar-and-Project-Files) — saving these settings into a project.
