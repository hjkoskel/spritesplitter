# Sprite Splitter

A single-page browser tool for cutting sprite sheets into separate PNG files. You can also clip **sub-pictures** out of each frame, for example the small part of an animation frame that changes. The result downloads as one ZIP with whatever folder layout you choose.

**▶ Use it here: [hjkoskel.github.io/spritesplitter](https://hjkoskel.github.io/spritesplitter)**

- One `index.html`, no build step, no libraries, no server.
- Everything runs locally in your browser. Images are never uploaded.
- PNG output keeps transparency. Pixel-art friendly: no smoothing when zooming.
- Can also save the frames as **Commodore 64 hardware sprites** in a C header for cc65: hires, multicolor, or several sprites stacked for more colours.

---

## Quick start

1. **Open a sprite sheet** with the button, drag-and-drop, or paste it (`Ctrl+V`).
2. **Define frames.** Drag rectangles on the image, add rows by hand, or use **Add a grid of frames** for regular sheets and animation strips.
3. **Give each frame a path** such as `player/walk/frame_01.png`. Folders are created inside the ZIP. `.png` is added if missing.
4. *(Optional)* **Add sub-pictures** to frames (see below).
5. Press **Process → ZIP**. Besides the images, the ZIP root contains `<zipname>.json`, the frame table in the import/export format, so you can load the same cut again later.

## Frames

Each table row is one frame: `x0`, `y0`, `w`, `h` in sheet pixels, plus an output path.

| On the image | Action |
|---|---|
| Drag on empty area | Create a new frame |
| Drag inside a frame | Move it |
| Drag the corner handle | Resize |
| `Alt` + drag | Create a new frame even on top of an existing one |
| Arrow keys | Nudge selected by 1 px (`Ctrl`: 8 px) |
| `Shift` + arrow keys | Resize selected |
| `Delete` / `Esc` | Delete selected / clear selection |
| `Ctrl` + mouse wheel | Zoom |

At 8× zoom and above, a pixel grid is drawn.

### Grid generator

Set the first cell's `x0`, `y0`, `width`, `height`, then the number of `columns` and `rows`, the `gap x` / `gap y` between cells, and a name pattern:

| Token | Meaning |
|---|---|
| `{i}` | running index, starting from *start #* |
| `{r}` / `{c}` | row / column |
| `{i:3}` | zero-padded → `007` |

Example: `anim/walk_{i:2}.png` → `anim/walk_00.png`, `anim/walk_01.png`, …

## Sub-pictures

Retro sprite animations often change only a small area between frames, such as a head, a hand or a muzzle flash. A sub-picture is a rectangle inside a frame that is exported as its own file.

- Add one with **+ sub** on a frame row, or `Shift` + drag inside a frame.
- Sub-picture `x0` / `y0` are **relative to the frame's top-left corner**, so moving the frame moves its sub-pictures too.
- Each sub-picture has its own path, which can use these tokens from its frame:

| Token | Meaning |
|---|---|
| `{name}` | frame file name without `.png` (unnamed frame → `frame_01`, `frame_02`, …) |
| `{dir}` | frame's folder |
| `{n}` | frame number, 1-based; `{n:3}` → `001` |
| `{s}` | sub-picture number within the frame |

Default: `{dir}/{name}_part{s}.png` → frame `anim/walk_03` gives `anim/walk_03_part1.png`.

**Copy selected frame's subs to all frames** gives every frame the same sub-pictures. This is handy when the changing part sits in the same spot in every frame.

### Is the full frame exported?

| Frame path | Has sub-pictures | `out` ticked | Exported |
|---|---|---|---|
| set | no | – | frame |
| set | yes | yes | frame + sub-pictures |
| set | yes | no | sub-pictures only |
| **empty** | yes | – | sub-pictures only |
| empty | no | – | ✖ error, nothing to export |

The line under each path shows the final resolved file name. Empty or duplicate output paths are marked red and block processing. Rectangles that go past the image or frame edge are marked orange; the area outside comes out transparent.

## Preview

Click any thumbnail in the table to open a large preview with sharp pixels.

- **◀ / ▶** step through frames. On a sub-picture, they step through the *same* sub-picture number in every frame, so you watch only the changing part.
- **Play** animates the sequence at the chosen fps. The scale stays fixed so the animation doesn't jump.
- Background: checkerboard, black, white or magenta.
- View: original, C64 (see below), or one C64 layer alone.
- Keys: `←` `→` step, `Space` play/pause, `+` `−` scale, `0` fit, `C` original / C64, `Esc` close.

## Commodore 64 hardware sprites

**C64 → .h** saves the same frames and sub-pictures as VIC-II hardware sprites in a C header for [cc65](https://cc65.github.io/). The file is named after the ZIP: `hero.zip` → `hero.h`. Open **C64 hardware sprites** in the side panel for the settings and the result of each animation.

### Layers: getting more colours

One hardware sprite has few colours, so sprites can be stacked on top of each other. Set the maximum number of hires and multicolor layers, for everything or for each animation (**H** and **M**):

| Hires | Multicolor | Result | Colours (+ transparent) |
|---|---|---|---|
| 1 | 0 | one hires sprite, 24×21 | 1 |
| 0 | 1 | one multicolor sprite, 12×21 double-wide pixels | 3 |
| 3 | 0 | three hires sprites, full resolution | 3 |
| 1 | 1 | hires outline and details over a multicolor sprite (default) | 4 |
| h | m | any mix, up to 8 | h + m + 2, or h without multicolor |

Hires layers are always in front. Layers that do not make the result better are left out, so single-colour art uses one sprite even if you allow more.

Two of the multicolor colours are **shared by all multicolor sprites** on the screen. *auto* chooses them to suit all animations in the file; fix them yourself if they must match other graphics.

### Animations

Frames whose paths differ only by the number at the end form one animation: `hero/walk_00.png`, `hero/walk_01.png` → `hero_walk`. All its frames get the same size, layers and colours, so your program only has to change the sprite pointers. Sub-picture *n* of those frames becomes an animation of its own. Frames that do not belong together should have different names, otherwise they have to share colours.

### Size, colours and transparency

- Frames larger than 24×21 are split into several sprites. If the frames have empty borders and cropping them saves sprites, they are cropped, and the offset is in the header.
- The VIC-II shows at most 8 sprites on one line. Animations that need more are marked red and block the export: use fewer layers, or untick them. More than 8 sprites in total is allowed, but your program then has to reuse sprites with raster interrupts.
- Each colour becomes the closest of the 16 C64 colours. *Sheet palette* tells which RGB version of them the sheet uses; *auto* takes the best fit.
- *Transparent: auto* uses the alpha channel, or the colour of the top-left pixel if the sheet has no transparent pixels.
- **exact** means every pixel shows its matched C64 colour. Otherwise the number of changed pixels is shown. Compare with **View: Original / C64** in the preview (click a thumbnail).

### Colour rules

Without rules every sheet colour becomes the nearest C64 colour, and the layer colours are chosen for the smallest error. Open **Colour rules** below the list of animations to change that, for all animations or for a single one. The same settings are in the JSON:

| In the panel | JSON | What it does |
|---|---|---|
| Sheet colour → C64 colour | `colorRules` | the C64 colour (or transparent) a sheet colour becomes. **±** is the tolerance: how similar other sheet colours must be to get it too |
| Fixed layer colours | `colorPick`: `hires`, `own` | colours the hires / multicolor layers must use, front to back. These layers are always kept, in this order |
| Which C64 colours matter: *avoid* | `colorPick`: `avoid` | never used for a layer; its pixels go to another colour |
| Which C64 colours matter: *important* | `colorPick`: `weight` | mistakes in this colour count more. Saves small details, such as eyes, when there are too few layers |

```json
"c64": {
  "colorRules": [
    {"from": "#ff8000", "to": "orange"},
    {"from": ["#202020", "#303030"], "tolerance": 8, "to": 0},
    {"from": "#00ff00", "to": "transparent"}
  ],
  "colorPick": {"avoid": ["brown"]},
  "groups": {
    "hero/walk": {
      "h": 2,
      "colorRules": [{"from": "#ff8000", "to": "yellow"}],
      "colorPick": {"hires": ["black"], "own": ["light red"], "weight": {"white": 4}}
    }
  }
}
```

- Colours are numbers 0–15 or names: black, white, red, cyan, purple, green, blue, yellow, orange, brown, light red, dark grey, grey, light green, light blue, light grey. This also works for the shared colours in `mc`.
- `from` is one `#rrggbb` or a list. `tolerance` also covers colours that differ by at most that much in each of red, green and blue. In the panel, colours covered this way show `≈` and the colour of that rule.
- `to` can also be `"auto"`: the nearest colour, even if a later or common rule says something else.
- A rule that names a colour in `from` always beats one that only covers it by tolerance, so a broad rule never takes over colours that you set one by one. Where tolerances overlap, the first rule wins; the panel keeps the rules with the smallest tolerance first.
- Rules of the animation come first, then, for a sub-picture, the rules of its frame, then the common ones. A colour without a rule becomes the nearest colour.
- Each `colorPick` key given for an animation replaces the common one. Common fixed colours are used only as far as there are layers.
- Fixed colours are marked with a yellow frame in the list of animations. More fixed colours than layers, or a colour that is both fixed and avoided, is shown there in red and blocks the export.

### Scaling

By default the art keeps its size. Two settings scale it to fit one 24×21 sprite instead:

| In the panel | JSON | Used when |
|---|---|---|
| *larger than a sprite* | `scalingOversize` | the frame needs more than one 24×21 sprite, after cropping empty borders if that is on |
| *smaller* | `scalingUndersize` | the whole frame is smaller than 24×21 |

| In the panel | JSON | Meaning |
|---|---|---|
| *split* / *keep size* | `"none"` | keep the size (default): large frames are split into several sprites, small ones are padded |
| *shrink / enlarge to fit* | `"fit"` | scale by whatever factor fills the sprite, keeping the proportions |
| *shrink ½ ⅓ … / enlarge 2× 3× …* | `"integer"` | only whole-number steps: ½, ⅓, … or 2×, 3×, …. Best for pixel art; a sheet saved at double size comes back pixel by pixel |

Set them for everything in the form, or for one animation in the list: each animation that is too large or too small for one sprite has the setting that applies to it below its **H** and **M**. In the JSON the settings of one animation go in `groups`. The name to use there is shown when you hover over the animation in the list:

```json
"c64": {"scalingOversize": "integer", "groups": {"boss/idle": {"scalingOversize": "none"}}}
```

- All frames of an animation get the same scale, so nothing jumps while it plays.
- Sub-pictures follow the scale of their frame (*as its frame* in the list), so they still fit on top of it. They use their own size only if they have a setting of their own or the frame is not exported.
- The `_OFS_X` / `_OFS_Y` offsets are in scaled pixels, and **exact** compares with the scaled picture.

### Using the header

For the animation `hero/walk` in `hero.h`:

| Name | Meaning |
|---|---|
| `hero_walk[frame][sprite][64]` | sprite data, ready to copy in 64-byte blocks |
| `hero_walk_color[sprite]` | own colour of each sprite |
| `hero_walk_dx[sprite]`, `hero_walk_dy[sprite]` | position of each sprite from the top-left one |
| `HERO_WALK_FRAMES`, `HERO_WALK_SPRITES` | number of frames, and of hardware sprites in one frame |
| `HERO_WALK_COLS`, `HERO_WALK_ROWS`, `HERO_WALK_LAYERS` | how those sprites are arranged; order is row, layer, column |
| `HERO_WALK_MULTI` | which sprites are multicolor, one bit each. With more than 8 sprites: `HERO_WALK_ROW_SPRITES` and `HERO_WALK_ROW_MULTI`, for one row |
| `HERO_WALK_OFS_X`, `HERO_WALK_OFS_Y` | where the sprites start inside the frame. If sub-pictures sit in different places in each frame: arrays `hero_walk_ofs_x[frame]`, `hero_walk_ofs_y[frame]` |
| `HERO_MCOLOR0`, `HERO_MCOLOR1` | the two shared multicolor colours |

```c
#include <cbm.h>
#include <string.h>
#include "hero.h"

#define SPRITE_MEM 0x3000                       /* free memory in the VIC bank, 64-byte aligned */
#define SPRITE_PTR ((unsigned char*)0x07F8)

int main(void)
{
    unsigned char s, wait, frame = 0;

    memcpy((void*)SPRITE_MEM, hero_walk, sizeof hero_walk);
    VIC.spr_mcolor0 = HERO_MCOLOR0;
    VIC.spr_mcolor1 = HERO_MCOLOR1;
    VIC.spr_mcolor = HERO_WALK_MULTI;
    for (s = 0; s < HERO_WALK_SPRITES; ++s) {
        VIC.spr_color[s] = hero_walk_color[s];
        VIC.spr_pos[s].x = 100 + hero_walk_dx[s];
        VIC.spr_pos[s].y = 100 + hero_walk_dy[s];
    }
    VIC.spr_ena = (1 << HERO_WALK_SPRITES) - 1;

    while (1) {
        for (s = 0; s < HERO_WALK_SPRITES; ++s)
            SPRITE_PTR[s] = SPRITE_MEM / 64 + frame * HERO_WALK_SPRITES + s;
        if (++frame == HERO_WALK_FRAMES) frame = 0;
        for (wait = 0; wait < 8; ++wait) waitvsync();
    }
    return 0;
}
```

Build it with `cl65 -t c64 -O -o hero.prg main.c`.

The header contains the data itself, so include it like this in one `.c` file only. In other files write `#define HERO_EXTERN` before the `#include` to get just the declarations.

## Saving the frame table

**Import / export…** shows the table as JSON. You can edit it, copy it, save it as `.json`, or load a file. Reusing a table on another sheet with the same layout is quick.

```json
{"zip": "hero.zip", "c64": {"h":1,"m":1,"mc":[-1,-1],"key":"auto","pal":"auto","crop":true,"scalingOversize":"none","scalingUndersize":"none","colorPick":{},"colorRules":[],"groups":{}}, "clips": [
  {"x":0,"y":0,"w":32,"h":32,"path":"hero/walk_00.png","out":true, "subs": [
    {"x":8,"y":2,"w":16,"h":12,"path":"hero/heads/head{n:2}.png"}
  ]}
]}
```

`c64` holds the C64 sprite settings and is optional: `h`/`m` layers, `mc` shared colours (−1 = auto), `key` transparent colour (`auto`, `alpha` or `#rrggbb`), `pal` sheet palette, `crop`, `scalingOversize` / `scalingUndersize` (see [Scaling](#scaling)), `colorRules` / `colorPick` (see [Colour rules](#colour-rules)), and `groups` with the settings of single animations. Unknown settings and wrong values are reported when you press Apply.

CSV is also accepted, one frame per line, with `sub,…` lines attaching sub-pictures to the frame above:

```csv
x,y,w,h,path
0,0,32,32,hero/walk_00.png
sub,8,2,16,12,hero/heads/head{n:2}.png
32,0,32,32,hero/walk_01.png
```

The current table, ZIP name, C64 settings, panel width and preview background are also remembered in the browser's `localStorage`. The image itself is not stored.

## Layout

Drag the bar between the image and the table to resize the side panel. Double-click it to reset. Table inputs widen with the panel.

## How it works

- Clips are drawn to an off-screen `<canvas>` and encoded with `canvas.toBlob("image/png")`.
- The ZIP is written by a small built-in writer: *store* method (PNGs are already compressed), CRC-32, UTF-8 file names, and folder entries.
- No dependencies and no network requests.

## Install as an app (PWA)

Sprite Splitter is an installable Progressive Web App and works fully offline after the first visit.

- **Chrome / Edge (desktop & Android):** click **⤓ Install app** in the header, or use the install icon in the address bar or the browser menu → *Install*.
- **Safari (iOS / macOS):** Share → *Add to Home Screen* / *Add to Dock*.

When installed on Chromium-based desktop browsers, the app also registers as a handler for PNG, GIF, WebP, BMP and JPEG files, so you can right-click an image → *Open with → Sprite Splitter*.

## Repository layout

```
index.html              the whole app
manifest.webmanifest    PWA manifest (name, icons, file handlers)
sw.js                   service worker: offline cache
icons/                  app icons (any + maskable), favicon, apple-touch-icon
```

All paths are relative, so the app works under a sub-path such as `/spritesplitter/`.

## Running locally / hosting

Open `index.html` directly in a browser; everything except offline install works from `file://`. For the full PWA, serve the folder over HTTP:

```sh
python3 -m http.server
```

GitHub Pages: push these files to the repository root (or `/docs`) and enable Pages for that branch in **Settings → Pages**.

### Releasing an update

Installed copies load the newest `index.html` whenever they are online, and fall back to the cached copy offline. If you change the icons, manifest or the file list, bump `VERSION` in `sw.js` (e.g. `"v2"`) so old caches are dropped.
