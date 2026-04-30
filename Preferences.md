# Preferences

The Preferences dialog (title bar → **Preferences**) controls global, per-user defaults — the values that seed every UI control when you start the app or click **New**. A `.muvp` project file's saved values always take precedence over these defaults when you load that project.

Preferences are written to `~/muvp/settings.json` when you click **Save** in the dialog. Anything you change but do not Save is discarded when the dialog closes.

## How the preference system works

The app resolves the value of every setting from a four-tier stack, in increasing precedence:

```
System defaults  (built into the app)
  ↓ overridden by
Managed defaults (an optional defaults.json file dropped next to the
                  app by an IT admin — used in corporate deployments,
                  ignored otherwise)
  ↓ overridden by
User settings    (your ~/muvp/settings.json — what the Preferences
                  dialog reads from and writes to)
  ↓ overridden by
Project file     (the values stored in the currently-loaded .muvp;
                  applies only while that project is open)
```

<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/d5737cc8-c099-4d71-a407-b8fcc7972e50" />


You normally only deal with the **User** tier. The **Managed** tier exists for studios that want to ship a baseline configuration to every workstation; it is empty unless someone explicitly creates it.

## Saving and reverting

The dialog has three relevant footer buttons:

- **Save** — writes your current edits to `~/muvp/settings.json` and re-seeds the running app's controls. The dialog stays open.
- **Reset to defaults** — deletes your user settings file. The app falls back to whatever the Managed tier and System defaults provide.
- **Close** (or the X / clicking outside) — discards any unsaved edits.

The dialog does not commit live as you type — you must click **Save** for changes to take effect.

## The tabs

The dialog is divided into sidebar tabs. Each is documented below.

- [Scene](#scene)
- [Preview](#preview)
- [Atlas](#atlas)
- [Quality](#quality)
- [Output](#output)
- [Other Options](#other-options)

---

## Scene

Settings related to assets, channels, and how files are interpreted as they enter the project.

### Default active texture types

The list of channels that a brand-new project starts with active. Default is `[Albedo, Normal]`.

When you open an existing project, that project's saved active list is used instead — the default here only applies to a fresh **New** project.

### Auto-assign channels from filename

Master toggle for the filename → channel guesser. On (default): newly added textures get a guessed channel based on their filename suffix. Off: every newly added texture lands on the first-active channel; you assign manually via the channel type dropdown list.

See [Channel Types](Channel-Types) for the rule details.

### Channel match rules

A table with one row per canonical channel. Each row has:

- **Display name** — the label shown in the UI. For canonical channels this is fixed. For `custom0..custom9` it is editable (click the pencil icon) so you can rename them to "ORM", "MRA", etc.
- **Regex** — an optional regex pattern that overrides the built-in filename rule for that one channel. Empty means "use the built-in rule". A non-empty pattern fully replaces the built-in rule for that channel only — other channels keep their defaults. An invalid pattern still suppresses the built-in rule, so the channel gets no auto-assign at all (your textures fall through to first-active).

Use the regex column when your studio's filename convention diverges from the built-in rules.

---

## Preview

Settings related to the preview viewer.

### Auto-switch to atlas after pack

On by default. After a successful pack the preview flips to atlas view automatically, so you immediately see the result. Turn off if you prefer to stay on whatever view you had — the Atlas / Source toggle is still clickable.

### Default Wireframe / Default Shells

The initial state of the two UV overlay toggles in the Preview header at app start. Default: Wireframe on, Shells off.

### Force Wireframe / Force Shells (mesh row only)

When a mesh row is selected in source view, the preview shows a black square (no source texture available). If both Wireframe and Shells are off, you see nothing. The Force toggles guarantee the corresponding overlay is on **only in this case** — your manual toggles for texture-view and atlas-view are not overridden.

### Preview cache size

How many recently-shown preview images to keep decoded in memory. Default is enough for a typical session. Lower it on memory-constrained systems; raise it if you frequently click between many large textures.

---

## Atlas

Default values for the Atlas group in [Controls and Pack](Controls-and-Pack).

- **Resolution** — the default atlas resolution for new projects.
- **Padding** — the default padding. The app's per-resolution defaults still apply unless you set a fixed value here.
- **Dilation** — the default dilation ring width.
- **Atlas format** — the default floor for the atlas format dropdown.

Loading a project always uses the project's saved values — these defaults only apply to a fresh **New** project.

---

## Quality

Default values for the Quality group in [Controls and Pack](Controls-and-Pack).

- **Filter** — the default sampling filter.
- **Packer** — the default packer. Bitmap is the recommended default.
- **Allow 90 UV rotation** — default state of the rotation checkbox (Bitmap packer only).
- **World-scale priority** — default state of the world-scale checkbox.

---

## Output

Default values for the Output and Pack group in [Controls and Pack](Controls-and-Pack).

- **Default output folder** — the folder pre-filled into a fresh project's output field. Leave empty to require the user to pick one before each pack.
- **Mesh format** — the default mesh format dropdown value.

---

## Other Options

Behaviour toggles that don't fit elsewhere.

### Ignore degenerate UV detection

On by default. A "degenerate" UV triangle is one whose three UV vertices are collinear or coincident — it has zero area in UV space.

- **On** — the pack skips over degenerate triangles silently and packs the rest of the mesh normally. The mesh is included in the queue.
- **Off** — meshes with any degenerate triangles are flagged as errors in the outliner and excluded from the pack.

Turn off if you suspect degenerate UVs are masking real authoring problems and want the pack to surface them. Otherwise leave on.

### Brute-force xatlas

Off by default. Only relevant when the Packer is set to **xatlas** — ignored when Bitmap is selected.

When on, xatlas tries every candidate offset for every shell instead of scanning diagonally from the origin. At 4 K this can raise pack time from ~1 second to several minutes for a few percent utilization gain. Use only for final shipping packs where atlas area matters more than iteration speed.

### Open output folder when done

Off by default. When on, a successful pack opens the output folder in your file manager (Explorer on Windows, Finder on macOS, etc.) so you can immediately see the new files.

---

## Where the file lives

`~/muvp/settings.json` (`C:\Users\<you>\muvp\settings.json` on Windows).

The file is plain JSON. You can copy it between machines to share your defaults, edit it by hand if you know what you are doing, or delete it (same effect as **Reset to defaults**). The app validates the file on load and silently coerces any bad values back to defaults — a corrupt or hand-edited file will not lock you out.

## See also

- [Active Texture Types](Active-Texture-Types) — per-project active list (different from the prefs default).
- [Channel Types](Channel-Types) — the rule table the Channel match rules section overrides.
- [Controls and Pack](Controls-and-Pack) — the controls that prefs seed.
