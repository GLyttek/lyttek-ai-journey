# The next edit: what a pixel-perfect SVG can lose

If I had a coding agent build a small tool for a video studio, I'd start with a boring job: update a season's worth of title cards. Change the series color from blue to orange and leave the sponsor alone.

For this test I made up a series and a sponsor and gave them exactly the same blue. I reduced the card to three squares. The two on the outside belong to the series. The sponsor gets the one in the middle.

## Which blue belongs to the sponsor?

The working SVG file defines two rectangles, `series` and `sponsor`. Each square refers to one of them through a `<use>` element.
In SVG, those instances stay linked to their source.[1]
So I can change the fill of `series` once and expect **orange, blue, orange** from left to right.

I wanted to know what I'd have to check before letting a tool save over the template. The smallest test I could think of was to save the card without making a single edit. A separate function then reopens the saved bytes in memory and tries the color change.

For the first version, Python's XML parser reads the template and writes it back out. In the second, I deliberately swapped the middle and right references. Both names still exist, with the right number of references to each.

For the third version, I used librsvg to draw the document into a Cairo graphics context.[2]
Cairo's SVG surface writes the drawing to another SVG file.[3]
The file format stays the same all the way through.

| File reopened | Before the edit | Result of `series` edit | Use as this template? |
|---|---|---|---|
| XML | BBB | OBO | pass |
| Swapped | BBB | OOB | hold |
| Redrawn | BBB | 0 targets | hold |

`B` is blue and `O` is orange. Each letter accounts for every pixel of a 16 × 16 square, including alpha. The comparison covers the full 48 × 16 image at that size, with the same renderer throughout.

The redrawn SVG still contained three vector paths. What disappeared was the name my tool needed. The lookup for `id="series"` found no target, so the function refused that edit.

I'd be more concerned about the second row in a batch job. The lookup succeeded, two squares turned orange, and one stayed blue. A check on the number of changed squares would have signed off on an orange sponsor.

## Could a better agent put the links back?

I tried the same export on the swapped layout while all three squares were still blue. This time I compared the SVG files themselves.

In this run, **the two exports were byte-for-byte identical**. When the color change came first, the exports showed `OBO` for the intended layout and `OOB` for the swapped one.

An agent given just the blue export could guess that the sponsor goes in the middle. It might even get it right. But it would have exactly the same evidence if the sponsor belonged on the right. I'd have to give it the original template or get the placement rule from the designer.

## I’d keep the exporter

The exporter that failed the template test still has a job. A batch process can read the master, change the color in memory and render finished cards into a separate directory. That produced `OBO` from the intact template.

Saving a working template calls for another check. I want the next tool in the workflow to open a copy of the proposed file and compare the sponsor’s position with the approved layout. Asking the candidate file where the sponsor belongs would let the swapped file supply its own answer key.

Only a separate save step should be able to replace the master, and only with the bytes that passed while the original version is still current. If a check is missing, the master stays put. I tested the files here. Enforcing those permissions is a proposal.

I'd keep the swapped file as a test case. If the designer moves the sponsor to the right next season, `OOB` becomes the right answer. Then it's my checker that needs fixing.

<details>
<summary>Reproduce the comparison offline in Python</summary>

Tested on Linux with Python 3.13.5, PyGObject 3.50.0, Pycairo 1.27.0, librsvg 2.60.0 and Cairo 1.18.4. The Python environment needs the Rsvg 2.0 introspection data and the PyGObject Cairo bridge. Run the block as a script with assertions enabled. It uses only the embedded SVG and in-memory buffers.

The reference result is fixed before scoring the candidates. `tiles` requires each square to have one uniform, recognized color. The two `hold` rows are expected observations, so the script's exit status alone is not a verdict on a file.

```python
from io import BytesIO
from xml.etree import ElementTree as ET
import cairo
import gi

gi.require_version("Rsvg", "2.0")
from gi.repository import Rsvg

source = b'''<svg xmlns="http://www.w3.org/2000/svg" width="48" height="16">
  <defs>
    <rect id="series" width="16" height="16" fill="#2050b0"/>
    <rect id="sponsor" width="16" height="16" fill="#2050b0"/>
  </defs>
  <use href="#series"/><use href="#sponsor" x="16"/><use href="#series" x="32"/>
</svg>'''


def paint(data, surface):
    box = Rsvg.Rectangle()
    box.width, box.height = 48, 16
    handle = Rsvg.Handle.new_from_data(data)
    if not handle.render_document(cairo.Context(surface), box):
        raise RuntimeError("render failed")


def tiles(data):
    image = cairo.ImageSurface(cairo.FORMAT_ARGB32, 48, 16)
    paint(data, image)
    image.flush()
    pixels = image.get_data().cast("I")
    stride = image.get_stride() // 4
    colors = {0xff2050b0: "B", 0xffff8000: "O"}
    result = ""
    for left in (0, 16, 32):
        (color,) = {pixels[y * stride + x] for y in range(16)
                    for x in range(left, left + 16)}
        result += colors[color]
    return result


def recolor(data):
    root = ET.fromstring(data)
    targets = root.findall(".//*[@id='series']")
    if len(targets) != 1:
        raise ValueError(f"{len(targets)} targets")
    targets[0].set("fill", "#ff8000")
    return ET.tostring(root)


def redraw(data):
    out = BytesIO()
    surface = cairo.SVGSurface(out, 48, 16)
    surface.set_document_unit(cairo.SVGUnit.PX)
    paint(data, surface)
    surface.finish()
    return out.getvalue()


root = ET.fromstring(source)
saved = ET.tostring(root)
_, middle, right = root.findall("{*}use")
middle.set("href", "#series")
right.set("href", "#sponsor")
swapped = ET.tostring(root)

assert tiles(source) == "BBB" and tiles(recolor(source)) == "OBO"
export = redraw(saved)
for name, data in [("XML", saved), ("Swapped", swapped), ("Redrawn", export)]:
    before = tiles(data)
    try:
        edited = recolor(data)
    except ValueError as error:
        after = str(error)
    else:
        after = tiles(edited)
    print(name, before, after, "pass" if (before, after) == ("BBB", "OBO") else "hold")

print("Same export bytes:", export == redraw(swapped))
print("Edit first, then export:", tiles(redraw(recolor(saved))),
      tiles(redraw(recolor(swapped))))
```

Observed output, with the intact layout first in the last line:

```text
XML BBB OBO pass
Swapped BBB OOB hold
Redrawn BBB 0 targets hold
Same export bytes: True
Edit first, then export: OBO OOB
```

</details>

## Sources

[1] https://www.w3.org/TR/SVG2/struct.html — W3C, SVG 2, §5.5: The use element

[2] https://gnome.pages.gitlab.gnome.org/librsvg/Rsvg-2.0/method.Handle.render_document.html — GNOME, librsvg: Rsvg.Handle.render_document

[3] https://www.cairographics.org/manual/cairo-SVG-Surfaces.html — Cairo, SVG Surfaces
