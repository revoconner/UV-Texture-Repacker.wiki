# Outliner

The left panel of the main window — sometimes also called the **Scene** panel. It lists every mesh you have added to the project; each mesh expands to show its bound texture children. The outliner is where you build up the input set for a pack.

<img width="1800" height="auto" alt="image" src="https://github.com/user-attachments/assets/c454877b-7763-4f8b-b361-1b60f1c2f67c" />

## Layers and blocks

Two terms used throughout this wiki:

- A **layer** is a single row in the outliner. There are **mesh layers** and **texture layers**. Texture layers can only ever exist as children of a mesh layer.
- A **mesh block** (or **mesh layer block**) is the visual grouping of one mesh layer plus all its texture-layer children. The block is what you see as a rounded panel; it gets highlighted when any of its component layers is selected.

## Anatomy of a mesh layer

```
[v]  [#]  mesh_name             10x10x5 cm . 17 shells . 1,234 verts
```

- **Caret** on the left — click to expand or collapse the texture-layer children.
- **Cube icon** — visual marker for "this is a mesh layer".
- **Mesh name** — derived from the file name. Hover for the full path.
- **Details on the right** — bounding-box size in scene units, UV-shell count, vertex count, and (when relevant) overlap count.

If a mesh layer has a problem — for example, no UVs — the row shows an error stripe and the details area shows the error text. Errored mesh layers are listed but do not get packed.

## Anatomy of a texture layer

```
        [thumb]  texture_name.png     2048x2048 . PNG 8-bit    [Albedo]
```

- **Tree connector** — a short L line to imply hierarchy.
- **Thumbnail** — 36 px image, loaded asynchronously.
- **Texture name** — the file name. Hover for the full path.
- **Details on the right** — width × height and image format.
- **Type pill** — the channel assigned to this texture (Albedo, Normal, Roughness…). Click to change.

Texture layers can be dragged between mesh blocks (see [Drag and drop](#drag-and-drop) below).

## Adding meshes

Three ways:

- Click **+ Mesh** at the bottom of the outliner. This will add the texture to the selected/highlighted block. If nothing is highlighted it will be added to the lowermost layer (you can drag and drop to arrange this later)
- Right-click an empty area of the outliner and choose **Add mesh…**.
- Use the title bar's **Open** button to open a `.muvp` project, which restores meshes saved earlier.

The file picker accepts OBJ, FBX, glTF, glb, PLY, and STL. Multi-select is supported — every selected mesh becomes its own mesh layer.

## Adding textures

Two ways:

- Select a mesh layer, then click **+ Texture** at the bottom of the outliner.
- Right-click a mesh layer and choose **Add texture…**.

Multi-select is supported. The app guesses each texture's channel from the filename (see [Channel Types](Channel-Types)). If a guess is wrong, click the channel type dropdown list on the texture layer and pick the correct channel.

## Removing layers

- Select one or more layers and click **− Remove** at the bottom of the outliner.
- Or right-click a layer and choose **Remove**.

Removing a mesh layer removes its texture-layer children along with it.

## Replacing a path

Right-click a mesh or texture layer and choose **Replace…**. A file picker opens. Picking a new file rewires the layer to that path; nothing else changes (channel assignment, position in the outliner, multi-select state are all preserved).

This is also how you fix a "missing on disk" layer after the original file was moved.

## Selecting

- **Click a mesh layer** to select it. The preview shows the mesh's UV space (a black square with the UV overlay drawn on top).
- **Click a texture layer** to select it. The preview shows the texture image with the parent mesh's UV overlay drawn on top.
- **Ctrl + click** a texture layer to add or remove it from a multi-selection.
- **Shift + click** a texture layer to range-select between the previously clicked layer and this one. Range selection is bounded to a single mesh's children.
- **Click a layer without a modifier key** to collapse a multi-selection back down to that single layer.

A multi-selected set of texture layers can be drag-moved as a group, removed in one action, and re-typed in one action via the channel type dropdown list popover.

The mesh block highlight follows whatever is currently selected: select any layer inside a block and the block lights up.

## Search

The search input below the outliner header filters layers live as you type:

- Plain text — case-insensitive substring match. `albedo` finds `wall_albedo.png` and `Albedo_2k.tga`.
- `*` — wildcard, matches zero or more characters.
- `?` — wildcard, matches exactly one character.
- Dots, parentheses, and other regex metacharacters are matched literally — you do not need to escape them.

Filter behaviour:

- A mesh layer that matches keeps the whole mesh block visible (with all its texture children).
- A texture layer that matches keeps its parent mesh layer visible but hides non-matching sibling texture layers.
- A mesh block whose mesh layer and all of whose texture layers miss the filter is hidden entirely.

Clearing the search box (or clicking the small X inside the field) restores the full tree.

## Drag and drop

In-app only. Dragging files in from the desktop / file manager is **not** supported — use the **+ Mesh** / **+ Texture** buttons.

The app supports two in-window drag gestures:

### Texture layers between mesh blocks

Drag a texture layer from one mesh block and drop it onto another mesh block to move the texture binding. The texture's channel assignment is preserved.

If you have a multi-selection of texture layers and you drag any one of them, the entire selection moves together.

The source mesh loses the texture; the target mesh gains it. Channel assignment carries over. If the target mesh already has a texture in that channel, both stay — there is no automatic replacement. Use the channel type dropdown list or the Active Texture Types dialog if you need to reconcile.

### Channel types between Available and Active

Inside the [Active Texture Types](Active-Texture-Types) dialog, channels can be dragged between the **Available** and **Active** columns (or, when an orphan exists, into the **Replacement** drop zone). Full walkthrough on that page.

## Context menus

Right click on the outliner is supported:

- **Right-click an empty area**: Add mesh
- **Right-click a mesh layer**: Add Texture (to this mesh layer), Change Mesh file (relocate the file to another path), Open in explorer, remove all textures (only for this block), remove mesh
- **Right-click a texture layer**: Assign to mesh (has sub-menu of all other meshes), change texture file  (relocate the file to another path), open in explorer, remove texture

<img width="300" height="auto" alt="image" src="https://github.com/user-attachments/assets/7ed353f6-c6ab-4a95-a197-8b4590e41694" />


_**Right-clicking does not change the selection — the menu acts on the layer you right-clicked, regardless of whether it was selected first.**_

## Footer toggles

- **Thumbnails** (status bar) — show or hide the small image previews on every texture layer.
- **Details** (status bar) — show or hide the right-aligned detail strings on mesh and texture layers.

Both toggles persist per project in the `.muvp`.

## Active Texture Types

The button next to the **Scene** label opens the Active Texture Types dialog. This controls which channels are available for the current project — affects both the channel pill dropdown and the filename auto-assign rules. Full walkthrough: [Active Texture Types](Active-Texture-Types).

## Errored layers

A mesh layer with an error gets a red diagonal-stripe background on the entire mesh block. The detail area shows the error text instead of (or alongside) stats.

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/5e34e7d8-4869-46c8-99d9-9cdfe2716cdf" />


Common causes:

- **No UVs** — the mesh has no UV channel. The app cannot pack it.
- **Missing on disk** — the file the layer points to no longer exists. Right-click → Replace.
- **Degenerate UV triangles** — one or more UV triangles have zero area, faulty IDs, etc. By default the app ignores these and packs the mesh anyway; you can change that in [Preferences](Preferences) → Other.

The pack-button counter beneath the controls reports `N has errors` so you know at a glance how many layers are flagged.

## See also

- [Active Texture Types](Active-Texture-Types) — choosing which channels your project uses.
- [Channel Types](Channel-Types) — filename → channel mapping rules.
- [Preview](Preview) — what selecting a mesh or texture layer shows.
- [Keyboard Shortcuts](Keyboard-Shortcuts).
