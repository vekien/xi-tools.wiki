# Events: Decompile and Recompile

Turn a retail event into editable JSON, change it, and write it back byte-exact.

## Decompile

```bash
xi event decompile 243 0x010F3054 --event 10003 -o laityn_10003.json --check
```

`--check` recompiles immediately and compares against the original bytes. Use it every
time — it's the proof the round trip held.

## Recompile

```bash
xi event cutscene compile laityn_10003.json --dry-run
xi event cutscene compile laityn_10003.json
```

`--dry-run` reports the event id, opcode count and Lua stub without writing.

Without it, the zone's event **and** dialog DATs are written in place. The command finds
the zone's DATs itself — you don't pass paths.

## Prove a whole zone first

```bash
xi event sweep 243 --check --jobs 8
xi event sweep 230 231 232 --check --jobs 8 --summary sweep.tsv
xi event sweep 243 --check --only 0x010F3007:58,0x010F30A6:10046
```

Decompiles and recompiles every event in a zone, comparing bytes. All 293 retail zones
sweep clean — so a failure on a zone you're working in means something specific to your
edit, not a general gap in the tooling.

`--summary` writes a TSV. `--jobs` parallelises.

## Suggested order

```bash
xi event explain 243 Laityn                                    # read it
xi event decompile 243 0x010F3054 --event 10003 -o e.json --check   # prove the round trip
# edit e.json
xi event lint 243 0x010F3054 --event 10003                     # pre-flight
xi event cutscene compile e.json --dry-run                     # preview
xi event cutscene compile e.json                               # write
```

## The JSON

It's the `xi.cutscene.v1` step vocabulary — the same format the compiler reads for
authored cutscenes. The typed opcode table the decompiler and compiler share means a
fixed-layout opcode has named fields rather than raw bytes.

## Undo

The compile writes the zone's event and dialog DATs. Restore them from their `.base`
backups.

## Next

* [Cutscenes](Cutscenes-How-They-Work)
* [Read an event](Events-Read-an-Event)
