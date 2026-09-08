# Title: Move the Main Menu

The **Select / Create / Delete / Config / Back** strip is a menu, not artwork. It
lives in `ROM/119/50.DAT` under the section tag `loby`.

The good news: moving an element moves its **label too**. The client draws the caption
relative to the element box, so there's no separate sprite to chase.

```bash
set DAT50=D:\cexi\catseyexi-client\Ashita\polplugins\DATs\catseyexi\ROM\119\50.dat
```

## List the menus

```bash
xi title menu %DAT50%
```

Shows each menu, its elements, their positions, ButtonIDs and nav links.

## Move one row

```bash
xi title menu %DAT50% --menu loby --elem 0 --x 436 --y 500 --w 143 --h 24
```

## Move the whole strip

```bash
xi title menu %DAT50% --menu loby --elem 0 --x 436 --y 500 --w 143 --h 24 --nav-up 4 --nav-down 3 --nav-left 1 --nav-right 1
xi title menu %DAT50% --menu loby --elem 2 --x 436 --y 530 --w 143 --h 24 --nav-up 1 --nav-down 5 --nav-left 3 --nav-right 3
xi title menu %DAT50% --menu loby --elem 4 --x 436 --y 560 --w 143 --h 24 --nav-up 3 --nav-down 4 --nav-left 5 --nav-right 5
xi title menu %DAT50% --menu loby --elem 3 --x 436 --y 590 --w 143 --h 24 --nav-up 5 --nav-down 1 --nav-left 4 --nav-right 4
```

The `--nav-*` values are **ButtonIDs**, not element indexes — they're what the arrow
keys and pad follow. Reorder rows on screen without rewiring nav and the keyboard
jumps around.

## Move the config panel

```bash
xi title menu %DAT50% --menu lob3 --x 20 --y 20 --w 360 --h 220 --nav-up 0 --nav-down 0 --nav-left 0 --nav-right 0
xi title menu %DAT50% --menu lob4 --x 20 --y 20 --w 360 --h 220 --nav-up 0 --nav-down 0 --nav-left 0 --nav-right 0
```

## Target by ButtonID instead

```bash
xi title menu %DAT50% --menu loby --btn 2 --x 554 --y 671
```

Element order in the file is **not** screen order, and index to label can shift.
ButtonID is stable: `1` Select, `2` Create, `3` Delete, `4` Config, `5` Back.

## Do all three variants

`loby` is the mouse menu. Two siblings carry the same five actions:

| Menu | Used by |
|---|---|
| `loby` | Mouse |
| `chsw` | Keyboard |
| `chs3` | Controller |

Patch all three or your change only applies to one input method.

## Vanilla positions

| Elem | Role | x, y | Size |
|---:|---|---:|---|
| 0 | Select Character | 354, 443 | 143x24 |
| 1 | Create Character | 354, 471 | 143x24 |
| 2 | Delete Character | 354, 499 | 143x24 |
| 3 | Config | 354, 555 | 143x24 |
| 4 | Back | 354, 527 | 143x24 |

## What you can't do yet

**Rename a button.** The element stores a numeric text id, not the words. The string
table for those ids hasn't been located, so rewording is unconfirmed.

## Next

* [Hide a Menu Item](Title-Hide-a-Menu-Item)
* [Move the Logo](Title-Move-the-Logo)
