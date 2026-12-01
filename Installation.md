# Installation

## Requirements

| | |
|---|---|
| Host | AUTOMATIC1111, Forge or reForge; or ComfyUI |
| Python packages | `numpy`, `scipy`, `Pillow` 9.2 or newer. Both hosts already ship them, so nothing is installed. |
| Node.js | Not needed. The editor ships already built. |
| Optional | `ultralytics` and a person segmentation model, so automatic placement keeps text off the characters (see below). |

## AUTOMATIC1111 / Forge / reForge

1. Open `Extensions` → `Install from URL`.
2. Paste `https://github.com/KazeKaze93/sd-comic-lettering` and press `Install`.
3. Restart the web UI.

Or from a terminal:

```
cd extensions
git clone https://github.com/KazeKaze93/sd-comic-lettering.git
```

After the restart a speech-bubble icon appears in the row of small tool buttons under `Generate`. If it does not, hard-refresh the page (Ctrl+F5).

## ComfyUI

```
cd ComfyUI/custom_nodes
git clone https://github.com/KazeKaze93/sd-comic-lettering.git
```

Restart ComfyUI. The node is `Comic Lettering`, in the category `image/postprocessing`. See [[ComfyUI]].

## Updating

Run `git pull` in the `sd-comic-lettering` folder, restart the host and refresh the browser page. If the editor still looks old, hard-refresh (Ctrl+F5).

## Fonts

Twenty-nine fonts ship in `fonts/bundled/`, taken from [google/fonts](https://github.com/google/fonts). Their licenses (SIL Open Font License 1.1 or Apache 2.0) are in `fonts/bundled/licenses/`.

- Put your own `.ttf` / `.otf` files into `fonts/`. They are listed first and are git-ignored, so an update never touches them.
- A few comic-looking system fonts are listed last, when the system has them.

![The bundled fonts](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/fonts.png)

## Keeping text off the characters (optional)

Automatically placed text (sound effects, and the caption with `auto` position) avoids characters when both of these are present:

- the `ultralytics` Python package (ADetailer installs it), and
- a person segmentation model named `person_yolov8*-seg.pt`.

The model is looked for in:

- `models/adetailer`
- `models/ultralytics/segm`
- a StabilityMatrix `Models/Ultralytics/segm` folder
- a sibling ComfyUI install

The `SDCL_PERSON_MODEL` environment variable can point at any other file. **Nothing is downloaded.**

Without them the status line in the editor says so, and placement goes by calm areas alone, which often means on a character. In that case drag the item or paint a `Keep out` area (see [[Bubbles and Areas]]).
