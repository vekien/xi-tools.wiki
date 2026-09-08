# Cutscenes: Compile

Turn `xi.cutscene.v1` JSON into event and dialog DATs.

```bash
xi event cutscene compile my_event.json --dry-run
xi event cutscene compile my_event.json
```

`--dry-run` compiles in memory and prints the event id and Lua stub without writing.
Always run it first.

## Options

| Option | Meaning |
|---|---|
| `--event-dat FILE` | Event DAT to append to. Default: resolved from the JSON's `zone` or `actor` |
| `--dialog-dat FILE` | Dialog DAT to grow. Default: matches the event DAT's zone |
| `--dry-run` | Compile in memory, print the event id and Lua stub, write nothing |

**You normally pass neither DAT.** The compiler resolves them from the `zone` or `actor`
field in the JSON. Override only when you're deliberately targeting a different DAT.

## It writes two DATs

Event **and** dialog. Any lines your cutscene prints have to go somewhere, so the dialog
table grows too.

That matters for undo — restoring only the event DAT leaves orphan strings behind.

## Where the JSON comes from

```bash
# the reliable route: start from something that works
xi event decompile 252 0x010FC08F --event 9506 -o oseem.json --check
# edit oseem.json
xi event lint 252 0x010FC08F --event 9506
xi event cutscene compile oseem.json --dry-run
xi event cutscene compile oseem.json
```

`--check` on the decompile proves the round trip before you change anything. If it
fails, stop — don't edit a file that doesn't reproduce.

## Prove the zone first

```bash
xi event sweep 243 --check --jobs 8
```

Decompiles and recompiles every event in the zone, comparing bytes. All 293 retail zones
sweep clean, so a failure means something specific to your target.

## Undo

Restore the zone's event and dialog DATs from their `.base` backups. If the cutscene
came from `dialogue new` rather than a compile:

```bash
xi event dialogue reset 245 --full
```

## Next

* [How cutscenes work](Cutscenes-How-They-Work)
* [Export cutscenes](Cutscenes-Export)
