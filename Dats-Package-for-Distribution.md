# Dats: Package for Distribution

Zip a built project into something other people can drop into their client.

```bash
xi dats package gyokko_mask
```

Writes `projects/packages/gyokko_mask.zip`.

Run it with no project name to get a picker.

## Choose the source

```bash
xi dats package gyokko_mask --from dir      # default — the base install, where builds land
xi dats package gyokko_mask --from pivot
xi dats package gyokko_mask --from hd
```

One source per zip. Default is `dir`, which is where `xi dats build` puts things.

## What goes in

* Every DAT the project's actions placed — all per-race DATs for gear
* Mount name / help / key-item string DATs, for mount actions
* The **full lookup table set**, so the new file ids resolve

Files are laid out ROM-relative inside the zip, ready to drop into an XIPivot overlay
folder.

**Build the project first.** Packaging reads each action's recorded result, so an
unbuilt project has nothing to collect.

## Shipping into a launcher build

```bash
xi dats release gyokko_mask
xi dats release gyokko_mask --to "D:\builds\myclient"
xi dats release gyokko_mask --no-dll
```

Stages the DATs, the full table set, and the patched `FFXiMain.dll` into
`<release>\Game\FINAL FANTASY XI\...`. It prompts for the folder if you don't pass
`--to`.

`--no-dll` leaves the DLL out. Include it if the project uses custom **gear** — the
client needs the gear-patch edit to accept those model ids.

## The table-size rule still applies

Anyone installing your zip ends up with your table set. Every lookup table the client
loads must be **byte-for-byte the same size** or the game crashes on load. That's why
the full set ships rather than just the changed entries.

If a user reports a crash on load after installing:

```bash
xi ftable tables
```

Mismatched sizes are almost always the cause.

## Next

* [Build a Project](Dats-Build-a-Project)
* [The New Wizard](Dats-The-New-Wizard)
