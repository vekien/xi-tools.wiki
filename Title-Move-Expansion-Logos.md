# Title: Move the Expansion Logos

The banner column down the right of the login screen is a stack of sprites on the
`ex1us`, `ex2us` and `ex5us` textures. `20logo` is the left panel.

## Cheat sheet

| Term | Means | Flag |
|---|---|---|
| **TL** | Top-Left corner | `--dest-tl X,Y` |
| **BR** | Bottom-Right corner | `--dest-br X,Y` |
| **dest** | Where it lands **on screen** | `--dest-tl` + `--dest-br` |
| **src** | Which part **of the texture** fills it | `--src-xy X,Y` + `--src-wh W,H` |

Corners are inclusive. Full detail on
[Move the Logo](Title-Move-the-Logo#cheat-sheet).

```bash
set DAT50=D:\cexi\catseyexi-client\Ashita\polplugins\DATs\catseyexi\ROM\119\50.dat
```

## Turn a banner slot into a full-height panel

```bash
xi title sprite %DAT50% --owner 20logo --index 0 --src-xy 0,0 --src-wh 512,1024 --dest-tl 0,0 --dest-br 256,576
xi title sprite %DAT50% --owner ex1us  --index 0 --src-xy 0,0 --src-wh 512,1024 --dest-tl 768,50 --dest-br 1024,562
```

* `--src-xy` / `--src-wh` select the region **of the texture** to draw.
* `--dest-tl` / `--dest-br` say where it lands on screen.

Taking the whole texture as the source and stretching it down the side of the screen
turns a banner into an art panel.

## Hide the rows you're not using

```bash
xi title sprite %DAT50% --owner ex1us --index 1 --dest-tl 2000,2000 --dest-br 2001,2001
xi title sprite %DAT50% --owner ex1us --index 2 --dest-tl 2000,2000 --dest-br 2001,2001
xi title sprite %DAT50% --owner ex1us --index 3 --dest-tl 2000,2000 --dest-br 2001,2001
xi title sprite %DAT50% --owner ex1us --index 4 --dest-tl 2000,2000 --dest-br 2001,2001
xi title sprite %DAT50% --owner ex2us --index 0 --dest-tl 2000,2000 --dest-br 2001,2001
xi title sprite %DAT50% --owner ex2us --index 1 --dest-tl 2000,2000 --dest-br 2001,2001
xi title sprite %DAT50% --owner ex2us --index 2 --dest-tl 2000,2000 --dest-br 2001,2001
xi title sprite %DAT50% --owner ex2us --index 3 --dest-tl 2000,2000 --dest-br 2001,2001
xi title sprite %DAT50% --owner ex2us --index 4 --dest-tl 2000,2000 --dest-br 2001,2001
xi title sprite %DAT50% --owner ex5us --index 0 --dest-tl 2000,2000 --dest-br 2001,2001
```

Parking them at 2000,2000 pushes them off-screen. There's also a flag:

```bash
xi title sprite %DAT50% --owner ex2us --index 0 --hide
```

`--hide` zeroes the destination quad so the sprite isn't drawn at all.

## Then replace the art

These panels are worth importing in HD — they're drawn magnified, so vanilla
resolution looks soft:

```bash
xi ui tex sx %DAT50%
# edit exports/ui/119/50/20logo.png and ex1us.png at 2x
xi ui tex si %DAT50% --hd-only 20logo,ex1us
```

See [Import in HD](UI-Import-In-HD) for why a plain import isn't enough.

## Next

* [Move the Logo](Title-Move-the-Logo)
* [Import in HD](UI-Import-In-HD)
