# Concepts

A short reference for what every important setting actually does to the pack. Read top to bottom or jump to a section.

- [Pixel-copy vs baking](#pixel-copy-vs-baking)
- [UV shells](#uv-shells)
- [Padding vs Dilation](#padding-vs-dilation)
- [Bitmap vs xatlas](#bitmap-vs-xatlas)
- [Rotation and tangent normals](#rotation-and-tangent-normals)
- [World-scale priority](#world-scale-priority)
- [Atlas formats and bit depth](#atlas-formats-and-bit-depth)

---

## Pixel-copy vs baking

The standard atlas pipeline in Blender, Substance, or 3ds Max **bakes** the new atlas: it sets up a renderer, casts rays from the new UV space onto the source mesh, samples whatever shader / material happens to be assigned, and writes the result.

Baking has known problems:

- **Misses occluded geometry** if the cage / projection distance is wrong.
- **Introduces sampling noise** that wasn't in the original textures.
- **Needs cage tuning** for non-trivial shapes.
- **Can fail silently** on hidden surfaces.

UV Texture Repacker does not bake. It does **pixel copy**: for every output texel, the app calculates which triangle of the new UV layout covers that texel, computes the barycentric coordinates inside that triangle, then looks up the same barycentric position in the matching source UV triangle and samples the source texture there.

What this means for you:

- **What the artist painted is what lands in the atlas.** No noise, no bias, no dropped pixels behind occluders.
- **No cage to tune, no renderer to set up.** The pack is a pure 2D operation.
- **Pack time is independent of geometric complexity.** A million-triangle hero asset and a hundred-triangle prop pack in roughly the same time at the same atlas resolution.
- **The trade-off**: this only repacks **existing** textures. It does not generate AO, curvature, or any other rendered output. For that you need a real bake — do that in your DCC first, then bring the resulting textures into UV Texture Repacker for repacking.

---

## UV shells

A **UV shell** (or UV island) is a connected piece of UV layout — a region of triangles that share UV vertices with each other. A typical asset has anywhere from one to a few hundred shells.

The packer treats each shell as an independent atomic unit. Shells are placed into the atlas one by one; they do not get split.

Two practical implications:

- **Many small shells fit into less space than one big shell of equivalent total area** because the packer has more freedom to slot them into gaps. But small shells suffer more from padding overhead (see below) and can produce a "messy" looking layout.
- **Overlapping UVs that share UV vertices stay together as one shell.** Mirrored or instanced UVs (where two halves of the geometry share the same UV space) are packed into one piece, exactly as the artist intended.

The number of shells per asset is shown in the [Outliner](Outliner) row's detail string. The total across the project is shown in the preview legend.

---

## Padding vs Dilation

Both reserve space around UV islands, but they do different things at different stages of the pack.

### Padding

A reservation made by the **packer** before the atlas is rasterised. Padding is the gap, in texels, that the packer leaves between adjacent shells. Increasing padding spreads shells apart in the atlas; the area between them stays empty.

Padding exists to give Dilation room to operate without bleeding one shell's pixels into another shell. As a rule of thumb, set Padding to be at least equal to Dilation.

### Dilation

A post-process step that runs **after** the pack finishes. For every empty pixel within `N` texels of a shell border, the dilation step copies the colour of the nearest in-shell pixel. The result is a "ring" of bled colour extending outward from each shell.

Dilation exists because:

- **Bilinear filtering** at the engine pulls in neighbouring pixels. Without dilation, a sample near the edge of a shell pulls in the empty atlas colour (usually black), producing a dark fringe.
- **Mip generation** averages 2 × 2 blocks of pixels into one. Without dilation, an island border at mip level 0 turns into a dark line at mip level 1 and a darker line at mip level 2.

Dilation is non-optional. The only choice is how wide the ring is.

### How they interact

```
[shell A]<-- padding -->[shell B]
   <- dilation ring -><- dilation ring ->
```

If dilation is wider than padding, dilation rings from two adjacent shells overlap, mixing each other's colours. Keep `Padding ≥ Dilation` to avoid this. The defaults already do.

---

## Bitmap vs xatlas

Two packers are available. Both produce a square atlas. They differ in how they find a layout.

### Bitmap (default)

An in-tree implementation tuned for this app. Characteristics:

- **Respects the requested resolution exactly.** A 2048 input gives you a 2048 × 2048 atlas. If the shells do not fit at the requested density, the packer scales them all uniformly to make them fit.
- **Constant time at any resolution.** A 1024 atlas and a 32 768 atlas take roughly the same time to pack — the packer works on a fixed-size internal bitmap regardless of the output resolution.
- **Brute-force quality.** The packer tries every reasonable position for every shell, in seconds.
- **Supports 90° UV rotation.** When **Allow 90 UV rotation** is on, shells may be placed sideways for a tighter fit.
- **Typical pack time**: ~1.5 seconds at any resolution on a modern CPU.

### xatlas

The well-known C++ packer (via Python bindings). Characteristics:

- **Treats the resolution as a hint.** A 2048 input may produce a 2900 × 2900 atlas because xatlas decided that fits more efficiently. The actual size is whatever xatlas picks.
- **Fast in default mode**, slow in brute mode (10–100× slower).
- **Does not support rotation in this app.** The Allow 90 UV rotation checkbox is disabled when xatlas is selected.
- **Typical default-mode pack time**: ~0.2 seconds at 2 K, ~1 second at 4 K. Brute mode at 4 K can take a couple of minutes.

**NOTE: Some of the limitations listed are due to implementation and not a limitation of the xatlas algorithm.**

### Which to use

- **Default to Bitmap.** It is faster, predictable, supports rotation, and respects your resolution choice.
- **Pick xatlas** when bitmap packer is not working as expected. Please submit a bug report if that happens.

---

## Rotation and tangent normals

When **Allow 90 UV rotation** is on (Bitmap packer only), the packer is allowed to rotate any shell by 90° counter-clockwise to fit it more tightly into the atlas. Only **one direction** (CCW) and **one step** (90°) are ever used. 180° and 270° add no real packing value because their bounding boxes match 0° and 90°.

### What changes for the artist

UV space looks "messier" — some islands are sideways relative to others. The atlas itself fits more shells per square pixel.

### What about normal maps?

A tangent-space normal map encodes a normal vector in the **tangent frame** of the surface. The tangent frame depends on the UV orientation. If you rotate the UVs by 90°, the tangent frame on the surface rotates with them — and the normal vector encoded in the texture must rotate by the same amount, otherwise lighting on the rotated shell looks wrong.

The app does this re-encoding automatically. Whenever a tangent-space normal channel is being packed and a shell ended up rotated, the pixels for that shell are re-shaded by the rule:

```
(R, G, B)  ->  (1 - G, R, B)
```

Alpha is untouched; the Z component (B) is untouched (the rotation is around the surface normal axis). World-space and object-space normal maps are **not** re-shaded — their encoded frame is independent of UV orientation.

You do not see any of this. A texture is treated as a tangent-space normal when its channel name contains `normal` but not `world` or `object`. Name your normal channels sensibly (`Normal`, `WSN`, `OSN`) and the right thing happens.

---

## World-scale priority

By default the packer treats every mesh as equal priority — a tiny coin and a large bag end up with the same allocation of atlas texels. The coin is sharp; the bag is blurry. This is fine if you have already balanced UV density across your assets.

When **World-scale priority** is on, the app pre-scales each mesh's UVs by:

```
sqrt(3D surface area / UV area)
```

before packing. The effect: meshes with more 3D surface area get proportionally more atlas texels. The bag and coin end up with similar texel densities — the bag fills most of the atlas, the coin gets a smaller corner.

### When to use it

- Your input meshes are unbalanced (someone authored at random UV scales) and you want a one-click rebalance.
- You are repacking many props at once and want texel density to follow physical size.

### When not to use it

- You have already balanced UV density by hand. The pre-scale will undo your work.
- Your input meshes use **mixed unit systems** — one mesh in centimetres, another in metres. The metric mesh will look 100× larger to the algorithm and dominate the atlas. There is no way for the app to detect this; the user has to make sure unit systems match.

**NOTE: This toggle only controls the relation of each mesh's size to the others in scene. It does not control each individual UV islands/shells. This is because we do not want to disturb each assets UV shell texel density. Remember, these are supposed to be finished meshes with texturing work already done.**

---

## Atlas formats and bit depth

The Atlas format dropdown in [Controls and Pack](Controls-and-Pack) is a **floor**, not a hard pick. The app may auto-promote it when needed:

- **Tangent-space normals always go to at least PNG 16-bit.** 8-bit normal maps band visibly under shading.
- **A 16-bit source promotes PNG 8-bit to PNG 16-bit.** No silent precision loss.
- **A floating-point source promotes PNG to EXR 32-bit.** No silent precision loss.

Practical consequence: a project mixing 8-bit albedo and 16-bit normal maps can ship `atlas_Albedo.png` (8-bit) and `atlas_Normal.png` (16-bit) from a single PNG-8-default selection. Set the floor to PNG 16-bit if you want every channel at 16-bit.

EXR atlases can be opened by most DCCs and engines. PNG 16-bit is supported by Unreal, Unity, Substance, Blender, and most other modern tooling.

**NOTE: Packing at higher bit depth will not add extra information if the original textures are of lower bit depth.**

---

## See also

- [Controls and Pack](Controls-and-Pack) — the controls these concepts apply to.
- [Channel Types](Channel-Types) — how channel names are detected from filenames.
- [Preferences](Preferences) — global toggles that affect pack behaviour.
