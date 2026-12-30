# C64 hardware sprite support: plan

Status: implemented in `index.html`. Section 9 lists what is left out.

Goal: turn the frames of a sprite sheet into Commodore 64 (VIC-II) hardware sprites and save them as a
C header for [cc65](https://cc65.github.io/). Hires and multicolor sprites are supported, and several sprites can be
stacked on top of each other to get more colours than one sprite allows.

The existing PNG/ZIP export must keep working exactly as before.

## 1. What the hardware gives us

| | Hires | Multicolor |
|---|---|---|
| Size | 24×21 pixels | 12×21 double-wide pixels (same area on screen) |
| Bits per pixel | 1 | 2 |
| Colours | transparent + 1 own | transparent + 1 own + 2 shared by **all** multicolor sprites |
| Bit values | `0` transparent, `1` own (`$D027+n`) | `00` transparent, `01` `$D025`, `10` own (`$D027+n`), `11` `$D026` |

- One sprite is 63 bytes (3 bytes × 21 rows), stored in a 64-byte block. The pointer value is `address / 64`.
- There are 8 hardware sprites, and at most 8 on one raster line. The lower sprite number is drawn in front.
- `$D01C` selects multicolor for each sprite separately, so hires and multicolor sprites can be mixed in one stack.

## 2. Stacking sprites (overlay)

A stack is described by two numbers: **H** hires layers and **M** multicolor layers.

| H | M | Result | Max colours |
|---|---|---|---|
| 1 | 0 | plain hires sprite | 1 |
| 0 | 1 | plain multicolor sprite | 3 |
| 3 | 0 | hires overlay, full resolution | 3 |
| 1 | 1 | hires outline/detail over multicolor fill | 4 |
| H | M | general case | H + M + 2 (or H when M = 0) |

Hires layers always go in front. This never loses anything: a hires pixel in front can be placed anywhere, while one
behind shows only where the multicolor layer is transparent.

H and M are upper limits. A layer that does not improve the result is left out, so simple art uses fewer sprites.

## 3. From frames to sprites

1. **Frames → animations.** Frames whose paths differ only by the trailing number form one animation:
   `anim/walk_00.png`, `anim/walk_01.png` → `anim_walk`. Sub-picture *n* of each of those frames forms its own animation.
   All frames of an animation share the same size, layers and colours, so animating only means changing sprite pointers.
2. **Transparency.** Alpha below 50 %, or a key colour. *Auto* uses alpha if the sheet has any, otherwise the colour of the
   sheet's top-left pixel.
3. **Colour matching.** Each source colour goes to the nearest of the 16 C64 colours (distance in OKLab). The sheet may be drawn
   in different RGB versions of the C64 palette: Pepto, Colodore, VICE, or pure RGB colours. *Auto* picks the one that fits best.
4. **Big frames → tiles.** A frame larger than 24×21 is split into columns × rows of sprites. If cropping the empty border
   saves sprites, it is cropped by the same amount in every frame of the animation, and the offset is written to the header.
   With multicolor layers the crop starts at an even x, so double-wide pixels stay aligned.
5. **Scaling.** Off by default. `scalingOversize` applies when a frame still needs more than one sprite after cropping,
   `scalingUndersize` when the whole frame is smaller than 24×21. Values: `none`, `fit` (any factor, proportions kept) and
   `integer` (½, ⅓, … or 2×, 3×, …).
   - Scaling is done on C64 colours, not RGB, so it makes no new colours. A new pixel takes the colour that covers most of its area
     and is transparent if less than half of it is covered.
   - One scale for the whole animation. A sub-picture follows its frame's scale, on the same pixel grid.
   - `integer` starts the crop at a multiple of the factor, so art saved at 2× or 3× size comes back exactly.
6. **Choosing colours.** Work with 2-pixel cells, because a multicolor pixel is two pixels wide. For a set of colours, the
   cost of a cell is the smallest error over all multicolor values, where each of the two pixels may instead be covered by a hires layer.
   Choose the colours with the smallest total:
   - per animation: hires colours and own colours, by greedy start and then replace/swap improvement
   - for the whole header: the two shared colours, by trying the pairs of the most used colours, unless the user has fixed them
7. **Encoding.** Write the bits, then decode them again. The preview and the "changed pixels" count come from the decoded bytes, so
   they show what the C64 will show.

## 4. Header format

For `hero.zip` the file is `hero.h`:

```c
#define HERO_MCOLOR0  2   /* $D025, shared: red */
#define HERO_MCOLOR1 10   /* $D026, shared: light red */

/* anim/walk: 4 frames */
#define ANIM_WALK_FRAMES  4
#define ANIM_WALK_COLS    1
#define ANIM_WALK_ROWS    1
#define ANIM_WALK_LAYERS  2
#define ANIM_WALK_SPRITES 2     /* hardware sprites per frame */
#define ANIM_WALK_MULTI   0x02  /* $D01C bits, bit n = sprite n */
#define ANIM_WALK_OFS_X   0     /* sprite block relative to the frame's top-left corner */
#define ANIM_WALK_OFS_Y   0
const unsigned char anim_walk_color[2] = {...};   /* $D027+n */
const unsigned char anim_walk_dx[2] = {...};      /* position of each sprite in the block */
const unsigned char anim_walk_dy[2] = {...};
const unsigned char anim_walk[4][2][64] = {...};  /* [frame][sprite][byte] */
```

- Sprite order: tile row, then layer (front first), then column. Sprites of one tile row are consecutive, which suits multiplexing.
- Byte 64 is not used by the VIC-II. It holds the colour (low nibble) and bit 7 = multicolor.
- Definitions by default, so one `#include` is enough. Other `.c` files define `HERO_EXTERN` first to get only declarations.
- `HERO_MCOLOR0`/`1` are always defined, so a program still compiles when its art changes to hires only.
- No time stamp: the same input gives the same file, so it works well in version control.
- Names are made valid for C and unique.

## 5. User interface

- New collapsible section **C64 hardware sprites**: default H and M, shared colours, transparency, palette, cropping, and
  a list of animations with their own H/M, an on/off tick, and the result (sprites, colours, changed pixels).
- New button **C64 → .h** next to **Process → ZIP**.
- Preview gets a view switch: original / C64 / each layer alone.
- Settings are saved in `localStorage` and in the exported JSON under `"c64"`. Files without it still load.
- `scalingOversize` and `scalingUndersize` can be set in the form for everything, and in the list per animation. An animation is
  either too large or too small, so its row shows only the setting that applies, or none if it fills one sprite. A
  sub-picture can always choose between following its scaled frame and a size of its own. The list and the preview show the scale.
- Colour rules (section 8) have a panel of their own: choose all animations or one, then a C64 colour and tolerance for each sheet colour, fixed
  layer colours, and avoided or important colours. It edits the same settings as the JSON.
- Unknown settings and invalid values in the JSON are reported on Apply instead of ignored.

Errors that block the export: more than 8 sprites on one line, or taller than 12 tile rows. Warnings: changed pixels, or
more than 8 sprites in total (needs a raster multiplexer).

## 6. Steps

- [x] Conversion core: palette, colour matching, colour selection, encoder, decoder
- [x] Header writer
- [x] Settings, animation list, export button, JSON import/export
- [x] Preview views
- [x] README
- [x] Checks (section 7)
- [x] `scalingOversize` / `scalingUndersize` in the JSON and in the panel
- [x] Colour rules in the JSON and in the panel (section 8)

## 7. Checks

| Check | Result |
|---|---|
| Colour selection against exhaustive search, random art | up to 2 layers: 150 of 150 optimal; 3–4 layers: 119 of 120 |
| Encoded bytes decoded by separate code, compared with the source | exact for hires, multicolor, mixed, tiled and cropped sprites |
| Header compiled with cc65 2.18, warnings as errors, normal and `_EXTERN` form | passes, also with names that need cleaning |
| Screen of the VICE emulator compared with the source pixels | 0 wrong pixels: hires, multicolor 2×2 tiles, hires over multicolor, 5 stacked hires, sub-picture offset, README example |
| Page in headless Chromium: export, preview, saved settings, JSON round trip | passes |
| PNGs in the ZIP compared with the version before this change | identical |
| Scaling `none`: headers compared with the version before scaling | identical |
| Scaling `integer`: art drawn at 2× and 3× compared with the 1× header | identical data, colours and offsets, including sub-pictures |
| Scaling in VICE: ×0.5 and ×0.25 sprites compared with separately scaled source | 0 wrong pixels, two frames each of walker, sub-picture and ball |
| Scaling set through the panel, for everything and per animation | passes; headers identical to the JSON-only version in 54 combinations |
| No colour rules: headers compared with the version before them | identical |
| Rules, fixed, avoided and weighted colours against exhaustive search, up to 3 layers | 260 of 260 optimal; fixed order kept, avoided colours never shown |
| Colour rules set through the panel, JSON round trip, 17 kinds of mistakes in the JSON | passes; every mistake is reported and changes nothing |
| Tolerance: rule lookup against a separate evaluation, 40000 random cases; typed in the panel with real key presses | identical; the field keeps focus while the panel updates |
| Same art with an exact and with a tolerance rule, compared with the header checked in VICE | identical |
| Rules and fixed layers in VICE: walker with 2 hires + 1 multicolor, 5 stacked hires, 2×2 tiles | 0 wrong pixels |

These were run by hand; the repository has no automatic tests. Random noise in all 16 colours is the slowest input: 96 frames of
48×42 take about 0.4 s with 1 + 1 layers and 24×42 about 1.5 s with 2 + 2.

## 8. Colour rules

Decided: the rules are available both in the JSON and in the user interface, and a colour without a rule goes to the nearest C64
colour, as before.

There are two separate decisions to control, so there are two settings. Both can be given for everything or per animation in `groups`.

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

**`colorRules`: which C64 colour a sheet colour becomes** (step 3 in section 3)

- `from`: one `#rrggbb` or a list. `tolerance`: largest allowed difference in each of R, G and B, default 0.
- `to`: a colour number 0–15, a colour name, `"transparent"`, or `"auto"` = the nearest colour, whatever later rules say.
- In the panel the tolerance is the **±** field of a colour that has a rule. Colours covered by it show `≈` and that colour.
- A rule that names a colour in `from` beats one that only covers it by tolerance. Otherwise a broad rule could take over a colour that
  was set by hand, whatever the order. Where tolerances overlap the first rule wins; the panel keeps the narrow ones first.
- The rules of the animation are tried first, then the common ones, then the nearest colour.
- A sub-picture also uses the rules of its frame, before the common ones, so both show the same colours.
- Rules do not take part in the *auto* palette choice. Otherwise a rule for one colour could change others that it does not mention.

**`colorPick`: which colours the layers get** (step 6 in section 3)

| Key | Meaning |
|---|---|
| `hires`, `own` | colours that hires / multicolor layers must use, front to back. Other layers stay automatic |
| `avoid` | colours that are never picked for a layer; their pixels go to the nearest picked colour |
| `weight` | importance of a colour, default 1. A higher number saves small details, such as eyes, when there are too few layers |

- A key given for an animation replaces the common one. Common fixed colours are cut to the number of layers.
- An avoided colour is replaced by the nearest allowed one when colours are chosen. An animation also does not use a shared colour
  that it avoids.
- `mc` stays the way to fix the shared colours, because they are the same for every animation. It accepts names too.
- Layers with a fixed colour are always kept, in the given order, so the sprite count and `_color[]` order stay the same when the art changes.
- Contradictions (more fixed colours than layers, a colour both fixed and avoided) can also be made in the panel, so they are shown
  in the animation list and block the export, instead of being an error on Apply.

## 9. Not in this version

- Sources drawn with one pixel per multicolor pixel (12 pixels wide)
- X/Y expanded sprites
- Removing duplicate or empty sprites, compression
- Other formats: `.prg`, `.spd`, assembler source
