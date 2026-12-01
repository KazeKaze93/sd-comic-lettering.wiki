# Getting Started

This page is for AUTOMATIC1111 / Forge / reForge. ComfyUI users start at [[ComfyUI]]; the editor itself works the same.

## Your first lettered image

1. Generate an image. Putting `speech bubble` in the prompt gives the script bubbles to fill.
2. Press the **speech-bubble icon** in the row of tool buttons under `Generate`. The editor opens over the page with the image from the gallery.

   <img src="https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/tool-icon.png" alt="The speech-bubble icon in the row of tools under Generate" width="340">

3. Type into the `Bubbles` field, one line per bubble. The number beside each line is the bubble it went into, matching the number on the image.
4. Press `To gallery` to put the result into the gallery, or `Save` to write it to disk.

There is no Apply button. Changes apply by themselves: a list or checkbox when it changes, a slider when you release it, a text field when you leave it or press Ctrl+Enter.

You can also letter a file of your own: switch the top-bar list from `From generation` to `Own image`, then drop a file onto the editor or click to choose one.

![The editor](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/editor.png)

## The editor at a glance

The editor has four parts: the top bar, the tool rail at the left, the image with a status line under it, and the panel at the right.

### Top bar

| Control | What it does |
|---|---|
| `From generation` / `Own image` | Which image is lettered: the one in the gallery of the tab you came from, or a file of yours. |
| Undo, Redo | Ctrl+Z, and Ctrl+Shift+Z or Ctrl+Y. Covers texts, look, hand placement and areas, fifty steps back. Inside a text field they undo typing. |
| `Frames and areas` (F) | Shows or hides everything drawn over the image, so you can see it exactly as it will be saved. |
| `Hold to compare` (C) | While held, shows the image without lettering. |
| `Auto on` / `Auto off` | Whether automatic mode is on; a click leads to the setting. Not in ComfyUI. |
| `Save` | Writes the lettered image to disk. |
| `To gallery` | Puts the result into the host's gallery and closes the editor. Not in ComfyUI. |
| `Close` | Closes the editor. Esc does the same; in a text field the first Esc only leaves the field. |

### Tools

| Tool | Key | What it does |
|---|---|---|
| Arrow | V | Drag captions, effects and areas; click an area to change it. |
| Bubble | B | Puts a ready-made bubble on the image. |
| Brush | P | Paints an area of any shape. |
| Eraser | E | Rubs out what was painted. |
| New area | N | The next thing you draw starts a new area. |

The keys follow their place on the keyboard, so they work in any layout, and do nothing while you type in a text field. See [[Bubbles and Areas]].

### Colors on the image

| Color | Meaning |
|---|---|
| Blue | Found or placed by the script: bubbles in the art, a caption or effect at its automatic place. |
| Purple | Placed or drawn by you: a moved caption or effect, and every area. |
| Red | An area to keep clear. |
| Dashed amber frame | A bubble that was found and left empty. |

Each found bubble carries its number in a round badge. The status line says how many bubbles were found and filled and warns when character detection is off. Once you place something by hand, it shows a count and a `Place all automatically` button.

### The panel

| Section | Contents |
|---|---|
| `Bubbles` | Text for the bubbles in the art, and its look. |
| `Caption` | Text outside the bubbles, and its look. |
| `Sound effects` | The effects and their look; `Shuffle` moves them elsewhere. |
| `Areas drawn by hand` | What the current tool will draw, and the areas so far. |
| `All text` | Settings shared by every kind of text. |
| `Automatic mode` | Lettering during generation. Not in ComfyUI. |

Sections fold, and a folded section summarizes what it holds in one line. Details are in [[Text and Look]].

## Saving

- **`Save`** saves the image the way the host saves its own images for that tab: same folder, file name pattern, numbering, format and subfolders, with `-lettered` added to the name and generation parameters kept. The status line names the file.
- **`To gallery`** shows the result in the gallery of the tab you came from and closes the editor. The host's own buttons (save, send to img2img, send to extras) then work on it as on any image.

The look is remembered between sessions in `user_settings.json` in the extension folder.

## Lettering every image automatically

Tick `Letter every new image while it is generated` in the `Automatic mode` section. The top bar then shows `Auto on`, and every generated image arrives in the gallery already lettered with the three texts and the look currently in the editor. You can still open the editor on such an image: it works from the clean copy.

Areas and hand placement are not used by automatic mode, because they belong to one image.
