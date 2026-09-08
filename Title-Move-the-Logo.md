# Title: Move the Logo

The login screen's logos, banners and copyright line are **sprites** in
`ROM/119/50.DAT`. Moving one means rewriting its destination quad.

## Cheat sheet

Every sprite is **two rectangles**: a *source* rect cut out of the texture, drawn into
a *destination* quad on screen.

| Term | Means | Flag |
|---|---|---|
| **TL** | Top-Left corner | `--dest-tl X,Y` |
| **BR** | Bottom-Right corner | `--dest-br X,Y` |
| **dest** | Where it lands **on screen**, in screen pixels | `--dest-tl` + `--dest-br` |
| **src** | Which part **of the texture** fills it | `--src-xy X,Y` + `--src-wh W,H` |

* **dest** sets position *and* size. A taller quad stretches the sprite.
* **src** picks the artwork. Leave it alone to keep drawing the same region.
* Corners are **inclusive** — a whole 256x256 texture is `src 255x255 @ (0,0)`.

The dest is usually **bigger** than the src, so the game upscales. Enlarging the
texture alone does nothing — the src rect still names the old extent, so you get the
top-left corner cropped. See [Import in HD](UI-Import-In-HD).

---

Set the path once so the commands stay short:

```bash
set DAT50=D:\cexi\catseyexi-client\Ashita\polplugins\DATs\catseyexi\ROM\119\50.dat
```

## See what's there

```bash
xi title sprite %DAT50% --list-owners
```

Owners are texture names — `titlwin`, `20logo`, `ex1us`, `ex2us`, `ex5us`, `wardrb`.
Drop `--list-owners` and pass `--owner` on its own to list that owner's sprites with
their current quads.

## Move the main logo

```bash
xi title sprite %DAT50% --owner titlwin --index 0 --dest-tl 259,100 --dest-br 757,370
xi title sprite %DAT50% --owner titlwin --index 5 --dest-tl 259,100 --dest-br 757,370
```

`--dest-tl` is `LEFT,TOP` and `--dest-br` is `RIGHT,BOTTOM`, in screen pixels.

**Two indexes, one logo.** The title screen keeps duplicate copies of several sprites
for different states. Move index 0 and the logo jumps back when the screen changes —
move its twin too.

## Move the terms-of-service logo

```bash
xi title sprite %DAT50% --owner titlwin --index 11 --dest-tl 250,80 --dest-br 393,190
xi title sprite %DAT50% --owner titlwin --index 22 --dest-tl 250,80 --dest-br 393,190
```

## Move the copyright line

```bash
xi title sprite %DAT50% --owner titlwin --index 2 --dest-tl 445,708 --dest-br 580,722
```

## Nudge instead of placing

```bash
xi title sprite %DAT50% --owner titlwin --dx 40 --dy -20
```

Adds to every destination X/Y for that owner. Good for shifting a whole group.

## Preview before writing

```bash
xi title sprite %DAT50% --owner titlwin --index 0 --dest-tl 259,100 --dest-br 757,370 --dry-run
```

## Notes

* The destination quad sets the **on-screen size** too — a taller quad stretches the
  sprite. Keep the aspect ratio unless you want it squashed.
* Changing the artwork rather than its position is [Edit UI Graphics](UI-Edit-Graphics).
* `--offset 0x23065a` targets a sprite by raw file offset when it has no clean
  owner/index — that's how the character-select icon gets resized.

## Next

* [Move Expansion Logos](Title-Move-Expansion-Logos)
* [Move the Main Menu](Title-Move-the-Main-Menu)
