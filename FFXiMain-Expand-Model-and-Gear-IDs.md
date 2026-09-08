# FFXiMain: Expand Model and Gear IDs

Do this **once** after a fresh client install, before you place any custom content.

```bash
xi ftable expand
```

That's it. It sets up both custom entity models and custom gear.

```bash
xi ftable info
```

Shows the ranges and what's free.

## What it actually does

FFXI finds every model through one shared lookup table indexed by a **file id**.
"Expanding" makes that array longer so higher file ids exist. It never moves or
renumbers anything already in it.

```
file_id
      0 -------- 109,700   retail content (never touch)
113,239 -------- 128,239   custom ENTITY band   (model id 15,000 - 30,000)
128,240 -------- 423,151   custom GEAR bands    (72 windows: 8 races x 9 slots)
```

## Where to put your content

| Content | Use model id | Why |
|---|---|---|
| **Entity** (mob / NPC / object) | **15,000+** | Retail's highest is ~11,241 |
| **Gear** (per race + slot) | **3,000+** | Retail per-slot tops out ~1,196 |

Start high on purpose. You'll use a few hundred ids and the gap stays enormous, so
retail's future content never collides with yours.

## Gear also needs a DLL patch

Growing the table gives you the file ids. The **client** still has to be willing to
look that high:

```bash
xi dll ffximain gear-patch --dry-run     # always preview first
xi dll ffximain gear-patch
```

This widens the gear model-group tables so the client accepts model ids up to 4095
per race and slot. First run creates `FFXiMain.dll.base` — that's your only clean
copy once patched, so keep it.

Full gear pipeline:

```bash
xi ftable expand gear          # grow the tables
xi dll ffximain gear-patch     # tell the client to look there
# then place content — see Add Custom Gear
```

## Just one side

```bash
xi ftable expand --no-gear       # entity buffer only
xi ftable expand entity 30000    # entity only, explicit ceiling
xi ftable expand gear 4095       # gear only, explicit per-slot max
xi ftable expand --dry-run       # print the plan, write nothing
```

## Every table must be the same size

The client loads **every** lookup table it can find and loops over each one's length.
If any table is larger than the first one loaded, the pass writes past the end of the
buffer and **the game crashes on load**.

So base install and pivot folder must match, byte for byte. `expand` handles this —
`--pivot` is on by default, it never shrinks below the largest existing table, and it
verifies all of them afterwards.

```bash
xi ftable tables     # every table size — check here if the game crashes after expanding
```

**Game crashes right after expanding?** A stray table of a different size is almost
always why. Re-run `xi ftable expand`, or `xi ftable reset`.

## Undo

```bash
xi ftable reset
```

Restores every table from its `.base` backup and deletes injected custom gear.

**This reverts everything** — entity and gear share the tables, so custom monsters go
too, not just gear.

## Don't change the layout later

Raising the entity ceiling shifts **every gear file id**. Set it before you inject
anything. To change it afterwards: `xi ftable reset`, then expand again — and rebuild
your projects.

## Next

* [Add Custom Gear](Dats-Add-Custom-Gear)
* [Add a Custom Entity](Dats-Add-a-Custom-Entity)
