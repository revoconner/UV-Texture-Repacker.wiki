# Outliner

The left panel of the main window. Lists every mesh in the project; each mesh expands to show its bound textures. The outliner is where you build up the input set for a bake.

## Anatomy of a mesh row

```
[v]  [#]  mesh_name             10x10x5 cm . 17 shells . 1,234 verts
```

- **Caret** on the left — click to expand or collapse the mesh's textures.
- **Cube icon** — visual marker for "this is a mesh".
- **Mesh name** — derived from the file name. Hover for the full path.
- **Details on the right** — bounding-box size in scene units, UV-shell count, vertex count, and (when relevant) overlap count.

If a mesh has a problem — for example, no UVs — the row shows an error stripe and the details area shows the error text. Errored meshes are listed but do not get baked.

## Anatomy of a texture row

```
        [thumb]  texture_name.png     2048x2048 . PNG 8-bit    [Albedo]
```

- **Tree connector** — a short L line to imply hierarchy.
- **Thumbnail** — 36 px image, loaded asynchronously.
- **Texture name** — the file name. Hover for the full path.
- **Details on the right** — width × height and image format.
- **Type pill** — the channel assigned to this texture (Albedo, Normal, Roughness…). Click to change.

Texture rows can be dragged between meshes (see [Drag and drop](#drag-and-drop) below).

## Adding meshes

Three ways:

- Click **+ Mesh** at the bottom of the outliner.
- Right-click an empty area of the outliner and choose **Add mesh…**.
- Use the title bar's **Open** button to open a `.muvp` project, which restores meshes saved earlier.

The file picker accepts OBJ, FBX, glTF, glb, PLY, and STL. Multi-select is supported — every selected mesh becomes its own row.

## Adding textures

Two ways:

- Select a mesh row, then click **+ Texture** at the bottom of the outliner.
- Right-click a mesh row and choose **Add texture…**.

Multi-select is supported. The app guesses each texture's channel from the filename (see [Channel Types](Channel-Types)). If a guess is wrong, click the type pill on the texture row and pick the correct channel.

## Removing rows

- Select one or more rows and click **− Remove** at the bottom of the outliner.
- Or right-click a row and choose **Remove**.

Removing a mesh removes its bound textures along with it.

## Replacing a path

Right-click a mesh or a texture row and choose **Replace…**. A file picker opens. Picking a new file rewires the row to that path; nothing else changes (channel assignment, position in the outliner, multi-select state are all preserved).

This is also how you fix a "missing on disk" row after the original file was moved.

## Selecting

- **Click a mesh row** to select that mesh. The preview shows the mesh's UV space (a black square with the UV overlay drawn on top).
- **Click a texture row** to select that texture. The preview shows the texture image with the UV overlay drawn on top.
- **Ctrl + click** a texture row to add it to a multi-selection.
- **Shift + click** a texture row to range-select between the previously clicked row and this one. Range selection is bounded to a single mesh's children.
- Click the **outliner background** to clear the selection. The preview falls back to "Combined source UV layout" — the UVs of every mesh stacked together.

A multi-selected set of texture rows can be drag-moved as a group, removed in one action, and re-typed in one action via the type-pill popover.

## Search

The search input below the outliner header filters rows live as you type:

- Plain text — case-insensitive substring match. `albedo` finds `wall_albedo.png` and `Albedo_2k.tga`.
- `*` — wildcard, matches zero or more characters.
- `?` — wildcard, matches exactly one character.
- Dots, parentheses, and other regex metacharacters are matched literally — you do not need to escape them.

Filter behaviour:

- A mesh row that matches keeps the whole mesh block visible (with all its textures).
- A texture row that matches keeps its parent mesh visible but hides non-matching sibling textures.
- A mesh whose row and all of whose textures miss the filter is hidden entirely.

Clearing the search box (or clicking the small X inside the field) restores the full tree.

## Drag and drop

### Texture rows between meshes

Drag a texture row from one mesh card and drop it onto another mesh card to move the texture binding. The texture's channel assignment is preserved.

If you have a multi-selection of texture rows and you drag any one of them, the entire selection moves together.

### What happens to the dragged row's mesh

The source mesh loses the texture; the target mesh gains it. Channel assignment carries over. If the target mesh already has a texture in that channel, both stay — there is no automatic replacement. Use the type pill or the Active Texture Types dialog if you need to reconcile.

### Dragging files from the desktop

This is currently disabled on Windows builds because of a conflict between the OS drag-from-Explorer system and the in-app drag system. Use the **+ Mesh** / **+ Texture** buttons instead. The native file picker that opens supports the same multi-select behaviour.

## Context menus

Right-click on any row to see actions specific to it:

- **Right-click a mesh row**: Replace…, Add texture…, Remove.
- **Right-click a texture row**: Replace…, Remove.

Right-clicking does not change the selection — the menu acts on the row you right-clicked, regardless of whether it was selected first.

## Footer toggles

- **Thumbnails** (status bar) — show or hide the small image previews on every texture row.
- **Details** (status bar) — show or hide the right-aligned detail strings on mesh and texture rows.

Both toggles persist per project in the `.muvp`.

## Active Texture Types

The button next to the **Scene** label opens the Active Texture Types dialog. This controls which channels are available for the current project — affects both the channel pill dropdown and the filename auto-assign rules. Full walkthrough: [Active Texture Types](Active-Texture-Types).

## Errored rows

A mesh row with an error gets a red diagonal-stripe background on the entire mesh card. The detail area shows the error text instead of stats.

Common causes:

- **No UVs** — the mesh has no UV channel. The app cannot pack it.
- **Missing on disk** — the file the row points to no longer exists. Right-click → Replace.
- **Degenerate UV triangles** — one or more UV triangles have zero area. By default the app ignores these and packs the mesh anyway; you can change that in [Preferences](Preferences) → Other.

The pack-button counter beneath the controls reports `N has errors` so you know at a glance how many rows are flagged.

## See also

- [Active Texture Types](Active-Texture-Types) — choosing which channels your project uses.
- [Channel Types](Channel-Types) — filename → channel mapping rules.
- [Preview](Preview) — what selecting a mesh or texture row shows.
- [Keyboard Shortcuts](Keyboard-Shortcuts).
