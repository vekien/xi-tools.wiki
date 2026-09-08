# Title: Move the Logo

The login screen's logos, banners and copyright line are **sprites** in
`ROM/119/50.DAT`. Each one has a destination quad (where it lands on screen) and a
source rect (which part of the texture fills it). Moving one means rewriting its
destination quad.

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
