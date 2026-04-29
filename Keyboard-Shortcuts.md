# Keyboard Shortcuts

UV Texture Repacker keeps a small, deliberate shortcut set. The goal is to cover the project lifecycle without overlapping with text-input keys, browser shortcuts, or accidental window resets.

On macOS, use **Cmd** wherever **Ctrl** is listed below.

## Project actions

| Shortcut | Action |
| --- | --- |
| **Ctrl + N** | New project. Prompts to save if there are unsaved changes. |
| **Ctrl + O** | Open a `.muvp` project. Prompts to save first. |
| **Ctrl + S** | Save the current project. Prompts for a path on the first save. |
| **Ctrl + Shift + S** | Save as. Always prompts for a new path. |

There is no Quit shortcut — close the window via the X button, Alt+F4, or your platform's standard close gesture.

## Outliner

| Shortcut | Action |
| --- | --- |
| **Click** a row | Select that row. |
| **Ctrl + click** a texture row | Add or remove from a multi-selection. |
| **Shift + click** a texture row | Range-select between the previously clicked row and this one (within a single mesh). |
| **Click empty area** | Clear the selection. |
| **Right-click** a row | Open the row's context menu. |
| **Double-click a channel** in the Active Texture Types dialog | Move it between Available and Active. |

## Preview

The preview viewer responds to mouse, not keyboard:

| Action | Result |
| --- | --- |
| **Wheel scroll** | Zoom in / out, anchored on the cursor position. |
| **Click and drag** | Pan. |
| **Reset view button** | Refit the image to the preview area at 100% fit. |

## What is intentionally **not** a shortcut

- **Esc** does **not** close dialogs. Close them via the X, the Cancel / Close button, or by clicking the backdrop. This is intentional — many text inputs in the app would conflict with an Esc-to-close binding.
- **Enter** does **not** confirm dialogs (with the one exception of the unsaved-changes prompt, where Enter triggers Save). Click the dedicated button.
- **F5** does **not** reload. The app blocks F5 specifically to prevent accidental state loss.
- **F12** does **not** open developer tools in shipped builds.
- **Delete** does **not** remove the selected outliner row — use the **− Remove** button or the context menu. This avoids accidental deletion when editing text in the search box.

## Things that always work, even outside the app's shortcut policy

Standard text-input shortcuts (Ctrl + C / V / X / A / Z / Y) work normally inside any text field — search boxes, output folder field, custom-channel rename, regex inputs. The app only blocks Ctrl-combos that would otherwise hit a global handler.

## See also

- [Title Bar and Project Files](Title-Bar-and-Project-Files) — what the project shortcuts do.
- [Outliner](Outliner) — multi-select details.
- [Preview](Preview) — pan / zoom behaviour.
