# Figure collage maker

Combine plots and images into one figure for your paper, thesis or slides, directly in your browser.

There is nothing to install and no account to create. Your images stay on your computer.

**Open the app:** https://mukkelian.github.io/figure-collage-maker/

## What it can do

- Add any number of images: PDF, SVG, PNG, JPEG, TIFF, WebP or BMP
- Move, resize, crop and layer each image freely
- Line images up with snapping, or arrange them all with equal gaps in one click
- Label each image, such as (a) or (b), with LaTeX support
- Choose the font, size, colour and position of every label
- Copy the settings of one image and paste them to another
- Export to PDF, SVG, PNG, JPEG or TIFF
- Save your work as a session file and continue later

## Quick start

1. Open the app and click **Add images**, or drop files onto the page.
2. Drag the images where you want them.
3. Click an image to see its settings and type its label.
4. Click **Export** and choose a format.

## Controls

| To do this | Do this |
|---|---|
| Move an image | Drag it |
| Resize an image | Drag a square corner |
| Crop an image | Drag a round handle on its side |
| Move a label | Drag the label |
| Move in small steps | Arrow keys (hold Shift for larger steps) |
| Switch snapping off for a moment | Hold Alt while dragging |
| Remove the selected image | Delete |
| Undo or redo | Ctrl+Z or Ctrl+Y |
| Copy or paste image settings | Ctrl+C or Ctrl+V |
| Duplicate the selected image | Ctrl+D |

On a Mac, use Cmd instead of Ctrl.

## Labels with LaTeX

Write normal text as it is, and put formulas between `$` signs:

| You type | You get |
|---|---|
| `(a)` | (a) |
| `(a) LaTiO$_3$` | (a) LaTiO₃ |
| `(b) $T_c = 150$ K` | (b) *T*<sub>c</sub> = 150 K |

## Which export format should I use?

| Purpose | Suggestion |
|---|---|
| Journal paper or thesis | **PDF, vector**: stays sharp at any zoom |
| Slides, email or web | **PNG**, file size *Medium* |
| A journal that asks for TIFF | **TIFF**, file size *Medium*: smaller without any loss |
| Editing in Inkscape or Illustrator | **SVG** |

**Compare sizes** in the export window shows how large the file will be at each level.

*Extreme compression* reduces the number of colours in PNG, TIFF and image PDF. Avoid it for colour maps, because the colours turn into visible steps.

## Good to know

- The app needs an internet connection to load its libraries.
- EPS files do not work in a browser. Convert them to PDF first, for example with `epstopdf plot.eps`.
- Anything outside the page is cut off in the export. **Fit page** adjusts the page to your images.
- A session file contains your images, so share it only with people who may see them.
- The app has been tested in Google Chrome.

## Run it on your own computer

Download `index.html` and open it in your browser. You still need an internet connection.

## Problems and ideas

Please open an issue in this repository. Say which browser you use and what kind of file you added.

## Built with

[PDF.js](https://github.com/mozilla/pdf.js),
[pdf-lib](https://github.com/Hopding/pdf-lib),
[MathJax](https://github.com/mathjax/MathJax),
[jsPDF](https://github.com/parallax/jsPDF),
[svg2pdf.js](https://github.com/yWorks/svg2pdf.js),
[UTIF.js](https://github.com/photopea/UTIF.js),
[pako](https://github.com/nodeca/pako) and the
[Liberation fonts](https://github.com/liberationfonts/liberation-fonts).
Thanks to everyone who maintains them.

## Maintainer

[Dr. Mukesh Kumar Sharma](https://github.com/mukkelian)
