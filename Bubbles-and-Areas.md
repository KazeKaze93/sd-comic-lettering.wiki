# Bubbles and Areas

## Moving things by hand

The caption, its drawn bubble and every sound effect can be moved with the Arrow tool (V).

- **Drag** a frame to move it.
- **Click** a frame to pick it. The corner square resizes it; the round knob on a stem turns it.
- **Arrow keys** nudge the picked item by one pixel, by ten with Shift.
- `Place automatically` beside a picked frame, or Delete, hands the item back to the script. `Place all automatically` in the status line does it for everything.

![A caption placed by hand](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/editor-handles.png)

A frame turns purple once you place it. What you placed stays put when texts or the look change, and everything placed automatically keeps off it. Text inside bubbles found in the art is always fitted by the script.

## Areas

When the model drew no bubble where you need one, make it yourself. An area is a place on the image you mark out; text is fitted into it. You type the area's text in a field right on the image, and its settings are in the `Areas drawn by hand` section.

### Ready-made bubbles

1. Take the Bubble tool (B). While no area is picked, the section shows the shape, the `Tail` (eight directions or none) and the `Bubble color`.
2. Drag on the image where the bubble goes, or just click for one of a handy size.
3. Type in the field that opens, then press `Done` or Ctrl+Enter. The bubble is painted, the text fitted, and the bubble becomes a row in the section.

![The five bubble shapes, and a dark one](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/bubble-templates.png)

![The Bubble tool](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/editor-bubble-tool.png)

### Painted areas

With the Brush (P), paint where text should go; the same text field opens. A slider sets the brush width, shown as a ring on the image.

- Paint that touches the picked area adds to it; paint elsewhere starts a new area.
- `New area` (N) starts a new one even on top of the picked area.
- The Eraser (E) rubs out whatever it passes over, in every area.

**Text along a stroke.** An area made of a single brush stroke starts with `Write along the brush stroke` on: the words follow the stroke's curve in the direction you drew it, with letters about as tall as the brush is wide. `Turn the text round` reverses it.

![A brush stroke with its text field and its card](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/editor-brush.png)

### Area types

With the brush in hand, the section first asks what the area is for:

| Type | What it does |
|---|---|
| `Text` | Text is fitted in, as large as the shape allows. Draw it `On the art`, or as a `Light bubble` / `Dark bubble` so any painted shape becomes a bubble. |
| `Effect` | One sound effect, sized to the area and centered. |
| `Mark` | One mark, as large as the area; pick it from the bar of marks in the field. `Mark color` sets its color. |
| `Censor` | Covers the art: `Black`, `White`, `Mosaic`, `Blur`, with `Strength, %`. `Ghost` instead repeats the area's picture three times behind it, fading, for fast motion (`Angle, °` sets the trail, `Strength, %` the spacing). |
| `Tone` | Screen tone: `Dots`, `Lines`, `Cross` or `Fade`, with `Dot size, %` and `Angle, °`. |
| `Lines` | `Focus`, `Speed`, `Tremor`, `Halo` or `Dashes`, with `Density, %` and `Angle, °`. `Tremor` and `Dashes` run beside a stroke; `Halo` makes spikes, such as a shock around a head. |
| `Window` | A framed inset: `Border`, `Double`, `Dark` or `X-ray` (a blue or custom-colored negative of what is underneath), with `Border width, %`. |
| `Keep out` | Nothing the script places lands there. Use it to protect a face or a detail. |

`Tone`, `Lines` and `Window` take a `Color` (`auto` is black). Covers, tones, lines and windows are painted under the lettering, and automatic text keeps off them.

![The new marks](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/new-marks.png)

![Covers, tones, lines and windows](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/painted-areas.png)

![Halo, ghost, x-ray, glow and a hatched heart](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/signs.png)

### Working with a picked area

Click an area with the Arrow, or click its row, to pick it. Its text field opens on the image, handles appear, and its row becomes a card with these extra controls:

| Control | What it does |
|---|---|
| Shape and `Tail` | For a ready-made bubble: change them later. |
| `Size, %` | Text size against what the area allows; above 100 it may reach outside. |
| `Tilt, °` | Tilt of the text. An effect tilts at random until you set it. |
| `Undo stroke` | Takes back the last thing drawn in this area. |
| `Delete` | Removes the area. |
| `Done` | Finishes; the card becomes a row again. |

The corner square resizes the area about its middle, the knob turns it, and a drag moves it; the text follows. Every other area is a single row with its color, number, type and the start of its text.

![An area picked with the Arrow](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/editor-area.png)

An area's tint shows only while you work on it. Pointing at it with the Arrow brings it back, and the Eraser shows every area.

![Three areas as drawn, and what was written into them](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/areas.png)

Areas and hand placement belong to the image they were made on. They survive closing and reopening the editor on that image and go with the next generation. Automatic mode does not use them.
