# How XI Tools Works

The model behind every command on this wiki. Read once.

## Everything is a DAT

FFXI stores its content in thousands of `.DAT` files under `ROM`, `ROM2` … `ROM9`.
Nothing is named — a DAT is found by a numeric **file id** resolved through lookup
tables (`FTABLE` / `VTABLE`).

XI Tools mostly hides that. You address a DAT by its path; the tools resolve file ids
when they need to.

## Configuration: `.env`

A `.env` file at the root of your checkout. Copy `.env.sample` and fill in what you need.

**The one trap:** every path in `.env.sample` is an **example, not a default**. Leave a
line commented out unless you're setting your own value. An uncommented example gets
copied into `.env` and read back as though you'd configured it — which hides the fact
that nothing is actually set.

### The paths that matter

| Variable | What it is |
|---|---|
| `FFXI_DIR` | Your main FFXI install. The default target for everything |
| `FFXI_PIVOT_DIR` | Your XIPivot / Ashita override folder — see below |
| `FFXI_HD_DIR` | HD asset-pack DATs, for publish-to-HD |
| `XI_TOOLS_DIR` | Root of this checkout. `texconv` and friends resolve against it |

### Optional, by feature

| Variable | Needed for |
|---|---|
| `BLENDER_PATH` | Anything with `--fbx`, and icon rendering |
| `TEXCONV_PATH` | Texture conversion. Defaults to `<XI_TOOLS_DIR>\misc\texconv.exe` |
| `XI_VGMSTREAM` | Decoding ATRAC3 audio (~36% of the music) |
| `XI_SERVER_DIR` | Server Lua, and it supplies the database login |
| `XI_NAVMESH_DIR` | Pre-baked `.nav` files |
| `XI_DB_*` | Database overrides. Usually unnecessary — `XI_SERVER_DIR` covers it |

### Advanced

| Variable | Default | Meaning |
|---|---|---|
| `CUSTOM_FTABLE` | `ROM10` | The ROM namespace all injected content uses |
| `XI_TEXTURE_CLAMP` | `2048` | Max injected zone-texture dimension |
| `XI_MAX_ENTITY_MODELID` | `30000` | Entity ceiling |
| `XI_MAX_GEAR_MODELID` | `4095` | Gear ceiling per race and slot |
| `XI_GEAR_RECOMMENDED_START` | `3000` | Suggested first custom gear id |

Changing the model-id ceilings shifts every gear file id — set them before injecting
anything. See [Expand model & gear IDs](FFXiMain-Expand-Model-and-Gear-IDs).

## The pivot problem

This causes more confusion than anything else in the toolset.

If you run a client with an XIPivot / Ashita override folder, **that copy is the one the
game loads.** Your base install is ignored for any DAT the overlay carries.

So editing `FFXI_DIR` and seeing no change in game usually means you edited the wrong
copy.

Three ways to hit the pivot:

```bash
# 1. per command
xi ui tex sx ROM/119/50.DAT --ffxi "D:\path\to\DATs\catseyexi"

# 2. pass the full path
xi ui tex si "D:\path\to\DATs\catseyexi\ROM\119\50.dat"

# 3. some commands sync it for you
xi ftable expand           # --pivot is on by default
xi dats build ...          # syncs the pivot's custom region after building
```

**Lookup tables are the exception that bites.** The client loads *every* `FTABLE`/
`VTABLE` it can find and loops over each one's length. If the pivot's tables and the base
install's tables are different sizes, the client reads past a buffer and **crashes on
load**. `xi ftable expand` keeps them in step; `xi ftable tables` shows every size.

## Passing DAT paths

Most commands take a **ROM-relative** path resolved against `FFXI_DIR`:

```bash
xi mesh export ROM/351/102          # trailing .DAT optional
xi anim list rom9/25/40             # case doesn't matter
xi zone export ROM/1/41
```

A full filesystem path works anywhere a ROM path does. Some groups also accept an id or
a name instead:

```bash
xi event explain 243 Laityn         # zone id + actor name
xi gear export HumeMale body 0      # race / slot / model id
xi mount export 50                  # mount id
xi fx set ROM/1/41 tki5             # DAT + effect FourCC
```

Zone **geometry** commands want the DAT path, not the zone id — `xi zone search jeuno`
turns a name into a reusable target.

## Where output goes

Under `exports/`, mirroring the DAT path:

```
exports/mesh/rom/7/97/          exports/zone/rom/1/41/
exports/anim/rom/9/25/40/       exports/ui/119/50/
exports/gear/rom/<sub>/<file>/  exports/fx/<rom>/<effect>/
```

Import commands look in the matching export folder automatically, which is why you
usually don't pass a path on the way back in.

## Backups and undo

Commands that rewrite a DAT keep a **`<dat>.base`** copy the first time they run, and
most rebuild from it every run after.

| To undo | Run |
|---|---|
| One DAT | Restore its `.base` file |
| A zone | `xi zone reset ROM/1/41` |
| Custom file-id registrations | `xi ftable reset` — reverts **all** custom content |
| A package | `xi dats undo <project>` |
| The client DLL | Restore `FFXiMain.dll.base` |

Note the stacking difference: most GLB imports **recompute from `.base`**, so edits
don't stack. A few commands (collision appends, object edits) **layer on the current
DAT**, so re-running adds again. Each page says which.

## Hidden commands

`xi <group> --help` doesn't list everything. Some commands are marked hidden — legacy
aliases, or surfaces kept for compatibility. **They still work**, and a few have no
public replacement:

| Hidden | Use instead |
|---|---|
| `xi zone list`, `xi zone tree` | `xi zone json`, `xi zone search` |
| `xi fx list`, `xi fx dump` | `xi fx json` |
| `xi gear list`, `xi mount list` | `xi gear json`, `xi mount json` |
| `xi zone object …` | `xi object …` |
| `xi ftable info`, `xi ftable tables` | no replacement — still the way to read table state |
| the whole `xi entity` group | no replacement for `xi entity look` |

Prefer the public form where one exists; a hidden command is the one likely to be
removed.

## `xi` vs `uv run xi`

Installed, the command is `xi`. From a source checkout, prefix with `uv run`:

```bash
xi zone export ROM/1/41
uv run xi zone export ROM/1/41
```

Identical. This wiki uses the bare form.

## Running a batch of commands

Any page's commands can go in a text file and run in one go:

```bash
xi run myscript.txt
xi run myscript.txt --dry-run     # print the expanded commands only
xi run myscript.txt -k            # keep going past a failing line
xi run myscript.txt --start 12    # resume from line 12
```

It skips blanks, `#` comments and code fences, and `set NAME=value` lines define `%NAME%`
for later lines — so a page of commands pastes in and runs as-is.

## Next

* [Before you start](Before-You-Start) — the short version
* [Expand model & gear IDs](FFXiMain-Expand-Model-and-Gear-IDs) — do this once on a fresh install
