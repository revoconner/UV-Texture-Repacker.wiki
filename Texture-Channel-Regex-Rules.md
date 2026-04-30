# Filename channel auto-assignment

When a texture is added to the scene, `guessChannelFromFilename` looks at the filename and tries to route it to the right canonical channel. The matcher is implemented in [`webui/main.js`](multi_uv_repack/webui/main.js) as `_CHANNEL_RULES` + `guessChannelFromFilename`; this document describes what it does in plain English.

## Matching rules

1. **Suffix-based, case insensitive.** The match anchors at the *end* of the filename stem. `wall_albedo.png` matches Albedo; `albedo_wall.png` does not.
2. **Strict word boundary.** A separator (space, underscore, hyphen, or dot) — or the start of the stem — must precede the suffix. `wall_d.png` matches Albedo via `d`; `wood.png` does not.
3. **Separator-tolerant inside multi-word variants.** `base color` is the same as `base_color`, `base-color`, and `basecolor`. Whitespace inside a variant becomes "zero or more separators" at match time.
4. **CamelCase counts as a separator.** `wallM.png` is treated as `wall_M` before matching, so it routes to Metallic.
5. **Trailing trash is stripped first.** Counters and version tags drop off the stem before matching: `(1)`, `.0001`, `_v01`, plain trailing digits. Iterates until stable, so `_v01.0001` peels off in order.
6. **Priority ordering.** Rules are checked top-to-bottom. The first match wins. More-specific rules (e.g. `World Space Normal`) sit above their generic counterparts (`Normal`) so shared substrings route correctly.
7. **Active-types filter.** A rule fires only if its canonical channel is in the user's active set. If no rule matches an active type, the texture falls back to the first active type.
8. **US/GB spellings.** `color` and `colour` (and the same for `colormap` / `colourmap` etc.) are listed as separate variants.

A 51-fixture self-test runs at startup and logs regressions to the dev console.

---

## Canonical channels and matched suffixes

Listed in priority order. `[X]` means a single-character or compact alias that only fires after a separator (so `dragon.png` is never Normal even though it ends in `n`).

### World Space Normal
matches: `world space normal`, `world space normals`, `world normal`, `world normals`, `wsn`

### Object Space Normal
matches: `object space normal`, `object space normals`, `object normal`, `object normals`, `osn`

### Bent Normals
matches: `bent normal`, `bent normals`, `bn`

### Normal *(tangent-space variants)*
matches: `tangent space normal`, `tangent space normals`, `tangent normal`, `tangent normals`, `tn`, `normal map`, `normal maps`, `normalmap`, `normalmaps`, `normals`, `normal`, `nor`, `nrm`, `n`

### Specular Color
*(checked above Albedo so `wall_specular_color.png` does not get caught by Albedo's `color` variant)*
matches: `specular color`, `specular colour`, `specularcolor`, `specularcolour`, `sc`

### Albedo
matches: `base color`, `base colour`, `basecolor`, `basecolour`, `color map`, `colour map`, `colormap`, `colourmap`, `albedo`, `diffuse`, `color`, `colour`, `col`, `bc`, `d`

### Roughness
matches: `roughness map`, `roughness maps`, `roughnessmap`, `roughness`, `rough`, `rgh`, `r`

### Glossiness
matches: `glossiness`, `gloss`, `gls`, `g`

### Specular Level
matches: `specular level`, `specularlevel`, `specular map`, `specularmap`, `specularity`, `specular`, `spec`, `s`

### Metallic
matches: `metalness`, `metallic`, `metal`, `mtl`, `met`, `mt`, `m`

### Ambient Occlusion
matches: `ambient occlusion`, `ambientocclusion`, `occlusion`, `ao`

### Emissive
matches: `emissive`, `emission`, `glow`, `em`, `e`

### Opacity
matches: `opacity`, `op`, `o`

### Height
matches: `height`, `h`

### Subsurface Scattering
*(three-letter `sss` checked before any rule that ends in `s` so it cannot be eaten by Specular Level)*
matches: `subsurface scattering`, `subsurfacescattering`, `sss`

### Vector Displacement
*(three-letter `vdm` checked before Displacement's `dm`)*
matches: `vector displacement`, `vector displacements`, `vectordisplacement`, `vdm`

### Displacement
matches: `displacement map`, `displacement`, `disp`, `dm`

### Anisotropy Angle
*(checked above Anisotropy so `wall_anisotropy_angle.png` does not stop at Anisotropy)*
matches: `anisotropy angle`, `anisotropyangle`, `angle`, `dir`

### Anisotropy
matches: `anisotropy`, `aniso`

### Curvature
matches: `curvature`, `cur`

### Cavity
matches: `cavity`, `cav`

### Convex
matches: `convex`, `conv`

### Sheen
matches: `sheen`

### Fuzz
matches: `fuzz`

### Bump
matches: `bump`, `bmp`

### Clear Coat
matches: `clear coat`, `clearcoat`, `coat`

### Transmission
matches: `transmission`, `trans`, `tr`

### IOR
matches: `ior`

### Thickness
matches: `thickness`, `thick`

### Flow
matches: `flow`

### Lightmap
matches: `lightmap`, `lm`

### Mask
matches: `mask`

### ID
matches: `id`

---

## Custom channels

`custom0` through `custom9` exist as canonical channel slots but have no auto-assignment rule. A user who wants a texture routed to a custom channel must drag it onto the row by hand or pick the channel from the type-pill popover.

---

## Examples

| Filename | Routes to | Why |
|---|---|---|
| `wall_albedo.png` | Albedo | exact suffix |
| `wall_BaseColor.png` | Albedo | CamelCase split → `wall_Base_Color`, `base color` variant matches |
| `wall_d.png` | Albedo | `d` alias, separator before it |
| `wood.png` | *(first active)* | ends in `d` but no separator → no match, fallback |
| `wall_world_normal.png` | World Space Normal | World rule precedes generic Normal |
| `wall_normal.png` | Normal | tangent-space default |
| `wall_specular_color.png` | Specular Color | Specular Color rule precedes Albedo |
| `wall_n_v01.png` | Normal | `_v01` stripped first, then `n` matches |
| `wall_normalmap.0001.png` | Normal | `.0001` stripped, `normalmap` matches |
| `wallM.png` | Metallic | CamelCase split → `wall_M` |
| `dragon.png` | *(first active)* | no rule matches, falls back |
