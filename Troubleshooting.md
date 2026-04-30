# Troubleshooting

Symptoms and what to try, in roughly the order they crop up.

<details>
<summary><h2>Preview</h2></summary>

### The selected layer is not being previewed.

If the preview is in "Atlas" mode, only the atlas is previewed. Selecting any layer in the outliner has no effect.

**Fix**: Switch to "Source" mode.

</details>

---


<details>
<summary><h2>Installation and launch</h2></summary>

### "WebView2 not found" on Windows

The app draws its window using Microsoft WebView2. Windows 11 and modern Windows 10 ship it; older systems may not.

**Fix**: install the WebView2 Evergreen runtime from [Microsoft's download page](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) and relaunch.

### macOS: "Cannot be opened because the developer cannot be verified"

Standard Gatekeeper warning for unsigned open-source builds.

**Fix**: right-click the app and choose **Open**, then confirm. macOS remembers the choice for next time.

### Linux: blank window or "WebKit2 not available"

The app needs WebKitGTK to draw.

**Fix**: install your distribution's `webkit2gtk-4.1` package (name varies). On Debian / Ubuntu: `sudo apt install libwebkit2gtk-4.1-0`. Other distros use a similar name.

### App opens but the window is white / blank

WebView2 (Windows) sometimes hangs on first paint after a system update.

**Fix**: close the app, end any leftover WebView2 processes in Task Manager, relaunch. If it persists, reinstall the WebView2 runtime.

</details>

---

<details>
<summary><h2>Loading meshes</h2></summary>

### "no UVs" on a mesh row

The mesh has no UV channel. Without UVs there is nothing to repack.

**Fix**: bring the mesh into your DCC, generate a UV unwrap, re-export.

### FBX file does not load

The optional FBX library is not installed in your build.

**Fix**: download a release that bundles `fbxsdkpy`, or install it from source via the project's `requirements.txt` (it is hosted on Inria's GitLab package registry, not PyPI — the `requirements.txt` already points pip at the right index). As a workaround, export the mesh to OBJ or glTF — both are well-supported and lossless for the UV repacker's needs.

### glTF / glb mesh imports but UV islands look broken

glTF read goes through `trimesh`, which merges vertices by position and can collapse UV seams. This is a known limit; see [README](https://github.com/Rev-Oconner/UV-Texture-Repacker) → Known limits.

**Fix**: re-export the asset as OBJ or FBX and import that instead.

### "missing on disk" on a row after moving the project

The file the row points to is gone (you moved the source folder, renamed a file, or unmounted a drive).

**Fix**: right-click the row → **Replace…** and pick the new path. If many rows are missing under the same parent folder, fixing one will offer to rebase the rest under the same new root.

</details>

---

<details>
<summary><h2>Loading textures</h2></summary>

### Texture imports but the channel guess is wrong

The filename did not match the rule for the channel you wanted.

**Fix**: click the channel type dropdown list on the texture layer and pick the right channel. If this happens repeatedly with your studio's filename convention, set a custom regex in [Preferences](Preferences) → Channel match rules so the auto-assign matches your convention next time.

### "EXR not supported"

The optional EXR library is not installed.

**Fix**: download a release that bundles `OpenEXR`, or install it manually. As a workaround, convert EXR sources to PNG 16-bit in your DCC.

### Texture row shows zero × zero or "PNG ?"

Inspection failed (corrupt file, locked by another process).

**Fix**: open the file in an image viewer to confirm it is intact. Re-export if needed. Re-add via the **Replace…** context menu.

</details>

---

<details>
<summary><h2>Channels and Active Texture Types</h2></summary>

### A channel I want to use is greyed out

That channel is not in the Active list for this project.

**Fix**: open **Active Texture Types** from the outliner header, move the channel from Available to Active, click **Confirm**.

### After removing a channel, the dialog asks me what to do with "orphan" textures

Removing a channel that still has textures assigned would leave those textures stranded. The dialog walks you through a replacement.

**Fix**: drag a channel into the Replacement drop zone — those textures get reassigned. Or click **Confirm** without picking, and the orphan textures will be removed from their meshes. See [Active Texture Types](Active-Texture-Types) for details.

### Custom channel name does not appear on someone else's machine

Custom channel renames are stored in your local preferences, not in the project file. Project files store the slot key (`custom0`), not your label, so portability survives — but the other person sees their own label (or `custom0` if they have not renamed it).

This is by design. Coordinate slot usage with your team if it matters.

</details>

---

<details>
<summary><h2>The pack itself</h2></summary>

### Pack aborts: "output folder is inside the input folder"

The folder you picked for the output contains one or more of your source meshes. The app refuses to overwrite your sources.

**Fix**: pick an output folder that is **outside** the folder hierarchy containing your inputs. A separate `out/` directory at the project root works fine.

### Pack aborts: "every asset has degenerate UVs"

Every mesh in the project has at least one zero-area UV triangle, **and** the **Ignore degenerate UV detection** preference is **off**.

**Fix**: turn **Ignore degenerate UV detection** back on in [Preferences](Preferences) → Other Options. Then re-Pack. The degenerate triangles will be skipped silently.

### Pack takes much longer than expected

Three common causes:

- You are at 16 K or 32 K resolution. These are inherently slow — minutes, not seconds. Drop to 4 K for iteration; reserve 16 K + for finals.
- You enabled **Brute-force xatlas** in preferences. This raises pack time 10–100×. Turn it off for iteration; only enable it for the final shipping Pack.
- The project has dozens of channels active. Each channel does its own transfer + dilation pass, so 12 channels take 6× as long as 2.

If none of the above apply and a 4 K bitmap Pack takes more than a minute, file a bug with the project file attached.

### Atlas comes out fine but the mesh I get back looks "exploded" in Blender / 3ds Max

The exporter welds positions, UVs, and normals independently by value. If your DCC still sees split vertices, check the import settings — disable any "split by UV seam" / "split by smoothing" import options.

If the issue persists, try setting the Mesh format dropdown to **OBJ** and re-packing. OBJ has the most predictable behaviour across DCCs.

### Atlas borders show dark fringes in-engine

Dilation is too narrow, or the engine is sampling at very high mip levels.

**Fix**: increase **Dilation** to 16 or 32 and re-Pack. If the engine generates many mip levels, you may also need to increase **Padding** to keep dilation rings from crossing.

### A normal map looks wrong on a rotated shell

If you Pack with **Allow 90 UV rotation** on but the normal map's channel is not recognised as a tangent-space normal, it will not be re-shaded.

**Fix**: rename the channel in the outliner to one containing `normal` (without `world` or `object`). Re-Pack. The pixels for rotated shells will now be re-encoded automatically.

</details>

---

<details>
<summary><h2> Project files</h2></summary>

### Cannot save: "permission denied"

You picked a path you do not have write access to (Program Files, system folders, a network share you are not authenticated to).

**Fix**: pick a location in your user folder or a project folder you control.

### Recent files entry won't open

The file was moved or deleted. The app shows an error and removes the entry from the list.

**Fix**: locate the file via your OS and reopen it directly with **Ctrl + O**. The new path will go back into the recent list.

### Saved a project, reopened it, some textures are now flagged red

The texture files have moved or been deleted since the save.

**Fix**: right-click each missing row → **Replace…**. If many rows share a moved root folder, fixing one will offer to rebase the rest.

</details>

---

<details>
<summary><h2>Performance</h2></summary>

### Window pan / zoom feels sluggish on a high-res atlas

Once the Pack finishes, the preview reads from a small `.preview.webp` sidecar — should always be smooth even at 32 K. If it's not, check that the sidecar exists in your output folder. Missing sidecar means the preview is decoding the full atlas every frame.

**Fix**: re-Pack to regenerate the sidecar. Do not delete `.preview.webp` files manually unless you really need the disk space.

### App uses lots of RAM during a 16 K Pack

Expected. A 16 K × 16 K × 4-channel atlas is 1 GB in memory, and there are intermediate buffers during the Pack.

**Fix**: drop the resolution to 4 K or 8 K for iteration and only Pack at 16 K when you are ready to ship.

### Pack first time vs second time

The first Pack of a session pays a 3–5 second one-time JIT compile for some inner loops. Subsequent Packs in the same session are noticeably faster. Closing and reopening the app re-pays the JIT.

</details>

---

## Still stuck?

1. Check the [FAQ](FAQ).
2. Search existing [issues](https://github.com/Rev-Oconner/UV-Texture-Repacker/issues).
3. Open a new issue with: a description of what you did, the OS you are on, the version of the app (visible in the title bar), and ideally the project file (`.muvp`) plus the input meshes / textures.
