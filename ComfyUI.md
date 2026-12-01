# ComfyUI

## The node

Add the `Comic Lettering` node (category `image/postprocessing`) between `VAE Decode` and `Save Image`. Its widgets hold the three texts and the whole look, and it letters every image that passes through it. Installation is on the [[Installation]] page.

![The node in a workflow](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/comfy-node.png)

## Using the editor

The node has the same editor as the web UI, behind the `Open editor` button at the bottom of the node.

1. Run the workflow once, so the node has seen an image.
2. Press `Open editor`. The editor opens over ComfyUI with that image, as it came into the node.
3. Work as usual: texts, look, dragging, bubbles, areas (see [[Text and Look]] and [[Bubbles and Areas]]).
4. Run the workflow again. It produces the picture the editor showed.

![The editor opened from the node](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/comfy-editor.png)

## Differences from AUTOMATIC1111 / Forge / reForge

| | |
|---|---|
| **The node stores everything** | Each editor change is written back into the node: texts and look into its widgets, hand placement and areas into a hidden `layout` field. The workflow file carries it all; `user_settings.json` is not used. |
| **`Save`** | Writes the picture into ComfyUI's output folder right away, as `ComfyUI_lettered_00001_.png` and so on. It is the main button of the top bar. |
| **No `To gallery`, no automatic mode** | The node letters every run by itself, so the `Auto` chip and the `Automatic mode` section are absent. |
| **Random seeds** | Hand placement and areas are stored as positions on the image, so with a new seed the next image gets them in the same places. |
| **Batches** | The editor shows the first image; the layout applies to all of them. |
| **`show_numbers`** | A node-only switch that draws each bubble's number instead of text, to check reading order without opening the editor. |

If the editor says `The node has no image yet`, run the workflow once first.
