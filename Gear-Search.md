# Gear: Search for Gear

Gear models are addressed by three things together: **race**, **slot**, and **model
id**. There's a separate model space per race and per slot, so "body model 172" means
nothing until you say which race.

```bash
xi gear search 172
```

## Narrow it

```bash
xi gear search 172 --race HumeMale
xi gear search 172 --race HumeMale --slot body
xi gear search coat --slot body --output found.json
```

## Races

`HumeMale` `HumeFemale` `ElvaanMale` `ElvaanFemale` `TaruMale` `TaruFemale` `Mithra`
`Galka`

## Slots

`face` `head` `body` `hands` `legs` `feet` `main` `sub` `ranged`

## List instead of search

```bash
xi gear json
xi gear json Mithra hands
```

(`xi gear list` also works but is a hidden legacy command.)

`json` dumps the full registry — every gear model to DAT mapping. Big, but it's the
authoritative map.

## Decoding a look string

If you have a 40-hex-char look blob from `npc_list`, it already contains every worn
slot:

```bash
xi entity look 01000d0822112221223122412251da6200701780 --resolve
```

`--resolve` adds the DAT each slot resolves to. (The `entity` group is hidden from
`--help`, but this is the only way to decode a look string.) See
[Bake an NPC Costume](Dats-Bake-an-NPC-Costume).

## Notes

Each slot word in a look packs the slot index in the top nibble and the model id in
the low 12 bits — which is why the gear ceiling is **4095**, a hardware limit, not a
tool choice.

## Next

* [Export a Gear Model](Gear-Export)
* [Import a Gear Model](Gear-Import)
