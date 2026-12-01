# Development

Developer documentation lives in the repository and is not copied here.

| Document | Contents |
|---|---|
| [docs/ARCHITECTURE.md](https://github.com/KazeKaze93/sd-comic-lettering/blob/main/docs/ARCHITECTURE.md) | The layers, the repository layout, how a render travels from a click to pixels. |
| [docs/CORE.md](https://github.com/KazeKaze93/sd-comic-lettering/blob/main/docs/CORE.md) | The Python core: `letter()`, `arrange()`, `draw()`, the scene format, pins, regions, the CLI. |
| [docs/API.md](https://github.com/KazeKaze93/sd-comic-lettering/blob/main/docs/API.md) | The HTTP routes and the messages between the host page and the editor. |
| [docs/DEVELOPMENT.md](https://github.com/KazeKaze93/sd-comic-lettering/blob/main/docs/DEVELOPMENT.md) | Building the editor, running it without a host, conventions, adding a mark, color preset or option. |

## Using the core on its own

From Python:

```python
from PIL import Image
from comic_lettering import Style, letter

image = Image.open("page.png")
result, info = letter(image, "Hi!\nYo.", caption="Last day of summer.", sfx="SPLASH",
                      style=Style(sfx_colors="ice"))
result.save("lettered.png")
```

From a terminal, in the repository folder:

```
python -m comic_lettering in.png out.png --text "Hi!\nYo." --caption "Last day of summer." --sfx SPLASH
```

In `--text`, `\n` moves to the next bubble, `|` breaks a line inside a bubble and `[6]` sets a bubble's size, for example `--text "Hi!\n[4]Go on,|ask nicely."`. Keep the quotes: a shell reads a bare `|` as a pipe.

## License

The code is licensed under the [GNU Affero General Public License v3.0](https://github.com/KazeKaze93/sd-comic-lettering/blob/main/LICENSE). Bundled fonts keep their own licenses (SIL Open Font License 1.1 or Apache 2.0) in `fonts/bundled/licenses/`. Images you letter are yours: the license covers the program, not its output.
