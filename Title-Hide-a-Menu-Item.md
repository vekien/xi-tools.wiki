# Title: Hide a Menu Item

Parking a menu row off-screen is **not enough** — the keyboard and pad still land on
it, because navigation follows ButtonID links, not screen position.

Three steps. Example: removing **Create Character** (ButtonID `2`).

```bash
set DAT50=D:\cexi\catseyexi-client\Ashita\polplugins\DATs\catseyexi\ROM\119\50.dat
```

## 1. Reroute its neighbours

Anyone whose Up/Down pointed at ButtonID `2` now skips to what was on the far side:

```bash
xi title menu %DAT50% --menu loby --btn 1 --nav-down 3
xi title menu %DAT50% --menu loby --btn 3 --nav-up 1
```

## 2. Isolate it

```bash
xi title menu %DAT50% --menu loby --btn 2 --isolate
```

Sets its Up/Down/Left/Right to `-1` so nothing can navigate into it.

## 3. Park it off-screen

```bash
xi title menu %DAT50% --menu loby --btn 2 --x -800 --y -800 --w 0 --h 0
```

Now the mouse can't reach it either.

## Repeat for keyboard and controller

```bash
xi title menu %DAT50% --menu chsw --btn 1 --nav-down 3
xi title menu %DAT50% --menu chsw --btn 3 --nav-up 1
xi title menu %DAT50% --menu chsw --btn 2 --isolate --x -800 --y -800

xi title menu %DAT50% --menu chs3 --btn 1 --nav-down 3
xi title menu %DAT50% --menu chs3 --btn 3 --nav-up 1
xi title menu %DAT50% --menu chs3 --btn 2 --isolate --x -800 --y -800
```

## ButtonIDs

`1` Select, `2` Create, `3` Delete, `4` Config, `5` Back.

Vanilla nav chain: `1 - 2 - 3 - 5 - 4 - (wrap to 1)`.

## Don't delete the element

Removing the record or lowering the element count is a **high crash risk**. Hide and
isolate instead — the result looks identical to the player.

## Also worth doing

Hiding Create in the UI doesn't stop character creation server-side. Deny it on the
server too if that's the actual goal.

## Next

* [Move the Main Menu](Title-Move-the-Main-Menu)
