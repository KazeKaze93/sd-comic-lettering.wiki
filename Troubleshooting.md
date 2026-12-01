# Troubleshooting

## Common problems

| What you see | What to do |
|---|---|
| No speech-bubble icon under `Generate` | Restart the web UI after installing, then hard-refresh the page (Ctrl+F5). |
| `Nothing to letter yet` | The tab's gallery is empty. Generate an image, or press `Letter your own image`. |
| `The image is gone from memory. Load it again.` | The server keeps the last six images. Close the editor and open it again on the image. |
| A bubble is not found | Lower `Darkest bubble fill` under `Bubbles` › `More…`, or put a ready-made bubble over it. |
| Something that is not a bubble gets text | Leave its line empty, or raise `Darkest bubble fill`. |
| Text lands on a character | Set up character detection (see [[Installation]]), drag the text, or paint a `Keep out` area. |
| A `Light bubble` area is not painted | An area is painted once it has text and the field is closed with `Done` or Ctrl+Enter. |
| The editor looks old after an update | Hard-refresh the page (Ctrl+F5). |
| A line of `Bubbles` shows `cap` or `—` | It fitted no bubble. Shorten it, lower `Smallest font, %`, start the line with a size such as `[6]`, or add a bubble of your own. |
| `the line breaks typed with "\|" do not fit` | Your lines would need a font below `Smallest font, %`, so the text was wrapped automatically. Break the longest line again, or start the line with a size (`[6]`) to keep the breaks at any size. |
| `The font "…" has no letters for …, so "Comic Relief Bold" was used` | The chosen font lacks glyphs for your text (for example, several bundled fonts have no Cyrillic). The default font drew that text instead. Pick a font that has the letters, or ignore the note. |
| The marks on the bars are plain characters, some in color | The host was not restarted after the update. Restart it. |
| ComfyUI: `The node has no image yet` | Run the workflow once first. |

Fonts without Cyrillic, per the README: `Bangers`, `Bebas Neue`, `Boogaloo`, `Bubblegum Sans`, `Chewy`, `Comic Neue Bold`, `Creepster`, `Gloria Hallelujah`, `Gochi Hand`, `Knewave`, `Sedgwick Ave Display`, `Londrina Solid`, `Londrina Solid Black`, `Luckiest Guy`, `Patrick Hand`, `Permanent Marker` and `MV Boli`.

## Known limits

- **What counts as a bubble.** A flat white, gray or lightly tinted (cream, beige) fill inside a dark outline, or a flat near-black fill inside a bright outline, with a smooth, nearly convex shape. Spiky and scalloped bubbles are found when the fill is white or gray and the outline closed, as are black bubbles on a light ground and tiny ones. Not found: bubbles without an outline, translucent or gradient bubbles, dark bubbles cut by the image edge, rectangular caption boxes. Use a ready-made bubble or a painted area for these.
- **False finds.** Anything that looks like a bubble, such as a blank sheet of paper, gets lettered. Leave its numbered line empty.
- **Narrow bubbles** cannot hold a long word at a readable size; such text goes to the caption.
- **Crowded images.** When a character fills most of the frame there may be no free place. A drawn bubble is then tried tall and narrow, then shrunk, and put where it covers the least, avoiding heads and bubbles first. The head is taken as the top quarter of a character, so this fails for a character lying down or upside down.
- **Fixed positions avoid nothing.** A caption set to `top` or a corner goes there regardless.
- **Sound effects** are placed for an estimated box, so a very wide font can make two effects touch.
- **No emoji font.** Only the 37 marks are drawn; other emoji show as a missing-character box.
- **One image at a time.** It letters single images; it does not lay out pages or make panels.
