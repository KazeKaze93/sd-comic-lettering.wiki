# Text and Look

## The three text fields

| Field | What goes in |
|---|---|
| **Bubbles** | One line per bubble, in reading order: top to bottom, left to right. An empty line leaves a bubble empty. Line breaks are chosen for you at the largest font size that fits. |
| **Caption** | Text outside the bubbles: straight on the art, or in a bubble drawn for it (`Put in a bubble` in the `Caption` section). |
| **Sound effects** | One per line. Each is drawn big, tilted and outlined in a calm, empty part of the art, clear of bubbles, characters, the caption and other effects. `THUD x3` stacks the word three times. `Shuffle` moves them all. |

A word may break after a hyphen you typed (`H-m-m`) when that lets the text be bigger.

![Two bubbles filled and two sound effects placed](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/sfx.png)

## Line breaks and size for one bubble

Two optional marks in a line of the `Bubbles` field change how it is fitted. They work the same in the editor, automatic mode, the ComfyUI node and the command line.

| Mark | Effect | Example |
|---|---|---|
| `\|` | A line break where you put it. Your lines are kept; the largest font at which they all fit is used. | `Go on,\|ask nicely.` |
| `[6]` at the start | The largest font tried in this bubble, in % of image height, replacing `Largest font, %` for this bubble. `[6%]` and `[6.5]` also work. | `[6]Go on, ask nicely.` |

They combine: `[4]Go on,|ask nicely.`

- If your own breaks do not fit at `Smallest font, %`, they are dropped, the text is wrapped automatically and the status line says so. Automatic mode, the node and the command line print the same message to the console.
- A line with `[…]` is always written into its bubble, never sent to the caption, and its breaks are kept down to 1.2% of image height. The size is a ceiling: text that does not fit is still made smaller.
- `|` and `[…]` only mean something in the `Bubbles` field. The caption and area texts take line breaks as you type them.

**Changed from earlier versions:** `|` used to be drawn as a character; it now breaks the line. A line that starts with a number in square brackets, such as `[3] apples`, now reads it as a size. Square brackets around anything else (`[sigh]`) stay text.

## Which bubble a line went to

| Marker beside the line | Meaning |
|---|---|
| Number in a filled badge | The line went into that bubble. |
| Number in a dashed, hollow badge | Empty line: that bubble was left empty. |
| `cap` | The line fitted no bubble and went to the caption. |
| `—` | No bubble was left for the line. |
| Number in a dashed gray badge | The text changed since the last draw; leave the field to redraw. |

Numbers are not always consecutive: a line that does not fit one bubble tries the next.

A line goes into a bubble only if it fits at a readable size in at most eight lines. In a tight bubble, emphasis is dropped first, then the longest words are hyphenated; a line that still does not fit goes to the caption and the next line takes that bubble. To always write into bubbles, however small, switch off `Text too long for a bubble goes to the caption` under `Bubbles` › `More…`; lines left without a bubble are then dropped.

## Marks and bigger words

Each text field has a bar on top:

| Button | Effect |
|---|---|
| `A+` | Makes a word bigger by wrapping it in stars: `*word*`. Uses the selection or the word at the caret. |
| Four marks | The marks used last; a click inserts one at the caret. |
| `More` | Every mark, in four groups: Love, Shine, Feelings and weather, Signs. |
| `Clear` | Empties the field. |

There are 37 marks (hearts, stars, sparks, notes, anger marks and more). Comic fonts have no such glyphs, so marks are drawn as shapes in the text's colors and work in every font. Typing the character works too, for example `♥` (or `<3`), `★`, `✨`, `💢`, `♪`, `💦`. Any other emoji shows as the font's missing-character box.

![The marks of a text field](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/marks.png)

## The look

Bubbles, the caption and sound effects each have their own look:

| List | What it does |
|---|---|
| **Font** | Each entry is shown in its own font. The caption can use `same as bubbles` or its own. |
| **Colors** | A preset: fill, outline, and sometimes a second outline, gradient or glow. `auto` is white with a dark outline (black inside a light bubble). `from the art` takes the strongest color of the image. `custom` uses your own colors. |
| **Mood** | How unruly the letters are, from `calm` to `shaky`. `scream` letters a shout by hand. `custom` uses your own sliders. |
| **Marks around** | Small marks scattered around a caption or an effect. `Marks color` in `All text` sets their color; `auto` uses the text's. |

![The color presets](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/colors.png)

![The moods](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/moods.png)

![Marks around a text](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/marks-around.png)

- **Custom colors.** With `Colors` set to `custom`, the section's `More…` shows each color with `auto` or `pick…`. The text color is shared by bubbles and the caption.
- **Gradient.** `Gradient to` is the color the letters fade to; leave it on `auto` for a flat color. Bubbles and caption share it; sound effects have their own. The presets `gold`, `candy` and `ice` have gradients built in. `Gradient angle, °` in `All text` turns every gradient (0 top to bottom, 90 left to right, 180 bottom to top).
- **Outline for bubble text.** `Outline width` under `Bubbles` › `More…`.
- **Custom mood.** With `Mood` set to `custom`, sliders appear under the list. There is one set, followed by every kind of text set to `custom`.

### Caption options

| List | What it does |
|---|---|
| **Position** | `auto`, `top`, `bottom`, `center` or a corner. `auto` takes the first spot clear of bubbles and characters. Fixed positions avoid nothing. |
| **Put in a bubble** | `oval`, `box`, `cloud`, `burst`, `thought`, `wavy`, `jagged`, `dashed`, `drip`, `torn`, `message`, `soft` or `label`. |
| **Bubble color** | `light`, `dark`, `black`, `gray` or `blue` (the last two are phone-message fills). |
| **Tail** | Direction of the tail, or none. `custom` aims it with `Tail direction, °` (0 right, 90 down). |
| **Bubble glow** | In `Bubbles` › `More…` of the caption, with a bubble drawn: a glow in the outline's color. |
| **Bubble fill**, **Fill gradient to** | With a bubble drawn: your own fill and a second color it fades to. |

![The bubble shapes of a caption](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/bubble-shapes.png)

Example combinations: black `torn` boxes with light letters, white bursts with the `scream` mood, a plain oval for quiet speech; `message` with `gray` or `blue`, and a `soft` patch behind a thought.

![Black torn boxes, bursts and an oval](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/balloon-styles.png)

![Messages, a soft patch and tremor lines](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/message-soft-tremor.png)

**Drips.** `Drips` in `All text` makes drips run down from the letters of every kind of text, from none at 0 to many and long at 1. They are the same every time; `seed` changes them.

![Dripping text and bubbles with a glow](https://raw.githubusercontent.com/KazeKaze93/sd-comic-lettering/main/docs/images/drips.png)

## More settings

Less frequent settings are behind `More…` in each section and in `All text`. Hover a short label to see it in full.

**`Bubbles` › `More…`**

| Setting | What it does |
|---|---|
| `Erase the letters the model drew` | Wipes a bubble clean before writing. |
| `Text too long for a bubble goes to the caption` | See above. |
| `Largest font, %` / `Smallest font, %` | Font size range in a bubble, % of image height. Below the smallest, a line counts as not fitting. |
| `Gap to the edge` | Space between text and the bubble's edge. |
| `Darkest bubble fill` | Darkest fill still taken for a bubble, 0 to 255; 120 at the start. Raise it if a gray object gets lettered; lower it for dim bubbles. |
| `Outline width`, `Outline color` | Outline around text on a bubble, as a share of font size; 0 (the start value) is none. Applies to found bubbles, your own bubbles, bubble-filled areas and a caption in a bubble. |
| `Glow of drawn bubbles`, `Glow color` | Glow around bubbles you draw yourself. |
| `Text color (shared with Caption)` | With `Colors` set to `custom`. |

**`Caption` › `More…`**: `Font size, %`, `Outline width`, `Shadow`, and with `custom` colors `Text color (shared with Bubbles)` and `Outline color`.

**`Sound effects` › `More…`**: `Font size, %`, `Largest tilt, °`, `Opacity`, `Glow` and `Glow color`, and `Color` with `custom` colors. Placement is not a number: use `Shuffle`, and Undo to go back.

**`All text`**

| Setting | What it does |
|---|---|
| `Capital letters` | Comic-style capitals. |
| `Soften edges, px` | Slight blur on letter edges to blend with the art. |
| `Uneven ink` | Ink thinner in places, like a worn stamp. |
| `Bend into an arc` | Curves the lines up or down. |
| `Tilt, °` | Tilts all text. |
| `Opacity` | How solid all text is. |
| `Pattern`, `Try another` | One number picks the letter wobble, where marks around text fall, and the outline of the caption's bubble. |
| `Reset the look` | Resets every look setting; `Keep the fonts` keeps the three fonts. |

**`Custom mood (shared by all text)`**: `Letters wobble`, `Letter sizes vary`, `Ragged edges`, `Lines tilt, °`, `Lines shift`, `Line spacing`.
