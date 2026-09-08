# Cutscenes: Export

Dump a zone's cutscenes so you can read them.

```bash
xi event cutscene export 243
xi event cutscene export ROM/2/48
```

Writes a `.txt` disassembly to `exports/event/cutscene/…` by default.

## Options

| Option | Meaning |
|---|---|
| `--json` | Save JSON instead of the default `.txt` disassembly |
| `-o`, `--output PATH` | Output directory |
| `--all-events` | Include **all** events, not just cutscene-flagged ones |
| `--no-opcodes` | Omit per-opcode disassembly lines — much shorter |
| `--actor ID` | Filter to one actor. Hex fine: `0x010E6001` |

## Reading a zone quickly

```bash
xi event cutscene export 243 --no-opcodes
```

Gives you the shape of every cutscene without the opcode noise — good for working out
which event you actually care about.

Then narrow:

```bash
xi event cutscene export 243 --actor 0x010E6001
```

## export vs decompile

Two different jobs, easily confused:

| | `cutscene export` | `event decompile` |
|---|---|---|
| Output | Readable disassembly, or JSON | `xi.cutscene.v1` JSON |
| Scope | A whole zone | One event |
| Round-trips? | Not byte-exact | **Yes**, with `--check` |
| Use it to | Browse and understand | Edit and recompile |

If you intend to **change** something, use
[decompile](Events-Decompile-and-Recompile) — that's the path with a byte-exact
guarantee.

`cutscene export` is for reading, and for `cutscene import`.

## Bringing it back

```bash
xi event cutscene import edited.json --dry-run
xi event cutscene import edited.json
```

Takes the JSON file, not a zone.

## Next

* [Compile a cutscene](Cutscenes-Compile)
* [Decompile and recompile](Events-Decompile-and-Recompile)
