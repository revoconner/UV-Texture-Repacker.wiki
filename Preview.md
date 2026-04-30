# Preview

The top of the right panel. Always 2D — there is no 3D viewport. The Preview shows whichever of these is most relevant to your current selection:

- The source texture you have selected (with the parent mesh's UV overlay on top).
- The source mesh's UV space (a black square with the UV overlay drawn on top, when only a mesh layer is selected).
- The packed atlas (after a bake, or whenever you flip to atlas view).

## Header row

```
Atlas > Albedo                          [Atlas | Source]  [WF] [SH] [reset]
```
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/474e5300-a9ec-449b-af63-f73c11d08e09" />

Left side — a **breadcrumb** describing what you are looking at:

| Selection | Breadcrumb |
| --- | --- |
| Nothing | `Combined source UV layout` |
| One mesh | `<mesh> > source uv layout` |
| One texture | `<mesh> > <texture> > source uv . texture` |
| Atlas view | `Atlas > <channel>` |

Right side — three controls:

- **Atlas / Source toggle** — flip between viewing the source asset and viewing the packed atlas. The Atlas side is greyed out until you have packed at least once.
- **Wireframe (WF)** and **Shells (SH)** — independent toggles for the UV overlay (see below).
- **Reset view** — refit the image to the preview area at 100% fit. Use this if you have zoomed or panned somewhere strange.

## The stage

The image area itself.

- **Wheel scroll** — zoom in and out. Zoom is anchored on the cursor position, so you can scroll into a specific spot.
- **Click and drag** — pan. Pan works at any zoom level.
- **Reset view button** — restore the centred fit.

Background is a top-to-bottom grey gradient. There is no checkerboard or grid — the gradient keeps the eye away from neutral textures (white, black) without clashing with the colour textures themselves.

## UV overlay

The Wireframe and Shells toggles in the header control an SVG overlay drawn on top of whatever image is showing.

- **Wireframe** — every UV triangle outlined in a thin accent colour. Line thickness stays constant under zoom.
- **Shells** — every UV island filled with a translucent accent fill. Adjacent triangles in the same shell do not double-blend; different shells overlapping each other accumulate alpha (which is the visual cue for overlapping islands — usually a sign of mirrored or instanced UVs).

Both toggles are independent. Both off — no overlay. Both on — shells underneath, wireframe on top.



## Source view

When **Source** is the active toggle:

- **No selection** — combined source UVs of every mesh, drawn over a 1024 × 1024 black backdrop.
- **One mesh layer selected** — that mesh's UVs over a 1024 × 1024 black backdrop. Use this to inspect a single mesh's UV layout.
- **One texture layer selected** — that texture as the backdrop, with its parent mesh's UVs drawn on top. Use this to see how the UVs sit on the painted texture.

When a mesh layer (no texture) is selected, you see only the wireframe over black — the mesh has no painted source to overlay. If both Wireframe and Shells are off in this case you will see a blank black square; toggle one on, or set the **Force wireframe / Force shells** preference (see [Preferences](Preferences) → Preview) to always show something here.

## Atlas view

After a successful bake the app automatically flips to atlas view. You can also flip to it manually any time via the **Atlas / Source** toggle (provided you have packed at least once).

The atlas view shows the packed atlas image with the bake's combined UV layout drawn on top.

### Channel selector

A pill dropdown on the right of the header lists every channel atlas the bake produced (Albedo, Normal, Roughness…). Clicking it opens a popover with one entry per channel; the swatch on the left of each entry is the channel's colour.

### Atlas mesh filter

A second pill dropdown sits to the left of the channel selector. Default is **All output mesh UV** — every output mesh contributes triangles to the overlay. Pick a single output mesh and the overlay narrows to only that mesh's UVs in the atlas — useful for "show me where mesh X actually lives in the atlas".

The filter is not saved to the project file — it always resets to "All" when you reopen a project. If you re-bake and the mesh you had filtered to is no longer in the output (you removed it), the filter silently degrades back to "All".

### Legend

The bottom-left of the preview shows summary stats:

<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/7359bca3-f150-416e-bf64-f104b13d5760" />

- Source view, no selection: `<N> uv shells · <M> triangles` totalled across every mesh.
- Source view, one asset selected: the same numbers for that one asset.
- Atlas view: `<N> total shells · <W>x<H> · <bit_depth>-bit` for the currently shown atlas.

## Preview during a bake

While a bake is in progress, an overlay dims the stage and shows the current pipeline stage and a percentage. The thin progress line in the status bar tracks the same percentage. When the bake completes:

- The preview switches automatically to atlas view (this can be disabled — see [Preferences](Preferences) → Preview → Auto-switch to atlas).
- The status bar shows `Pack complete in N s · utilization P%` and stays that way until you start another bake or open a new project.

<img width="495" height="auto" alt="image" src="https://github.com/user-attachments/assets/65c70b41-b2d3-40ae-a92b-c1f6da0db7ac" />

## Preview cache

The preview decoder is fast even on large atlases because every channel atlas gets a small `.preview.webp` sidecar written next to it during the bake. The Preview reads the sidecar instead of decoding the full atlas, so an 8k or 16k atlas previews instantly. If you edit an atlas externally, the sidecar's modification time is older than the atlas — the Preview detects this and falls back to decoding the full file.

## Things to know

- **The preview never re-bakes anything.** Switching settings, switching channels, toggling the wireframe — none of these run the packer. The bake only happens when you press **Pack**.
- **The preview is 2D only.** There is no 3D viewport. If you need to verify the atlas on a mesh, take the output mesh and packed atlas into your DCC or engine.
- **Atlases are square.** The atlas resolution control is one number (not W × H). A non-square xatlas layout is embedded in a square; unused area stays black.

## See also

- [Outliner](Outliner) — selection and what the preview shows.
- [Controls and Pack](Controls-and-Pack) — the settings that drive the next bake.
- [Concepts](Concepts) — UV shells, padding, dilation, packer choice.
