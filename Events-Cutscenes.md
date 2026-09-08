# Events: Cutscenes

A cutscene is an event that moves the camera, animates actors, and prints dialogue.

## The commands

```bash
xi event cutscene export
xi event cutscene import
xi event cutscene compile my_event.json
```

`compile` finds the zone's event and dialog DATs itself — you don't pass paths.

```bash
xi event cutscene compile my_event.json --dry-run
```

Reports the event id, opcode count and Lua stub without writing.

## Where the JSON comes from

Two routes:

**Decompile a retail cutscene** and edit it — the reliable path, because you start from
something that already works:

```bash
xi event decompile 252 0x010FC08F --event 9506 -o oseem.json --check
```

**Author from scratch** in the `xi.cutscene.v1` step vocabulary. Harder, because nothing
validates that your scene makes sense until it runs.

## Animation needs a schedule

A cutscene fires animation with an action tag, and the client only ever schedules
**routines** — never raw clips. An imported clip won't appear in the editor's Anim
dropdown until it's wrapped.

This catches everyone. See [What is a schedule](Anim-What-Is-a-Schedule).

## Cameras: stay in the safe band

Custom camera scene ids resolve to file ids, and **high-tier ids around 71k crash the
client**. Only the mid band is safe.

Read `docs/events/camera_scene_ids.md` in the repo before changing anything that
publishes a camera. This is the one place in the event system where getting it wrong is
a crash rather than a wrong-looking scene.

## Testing loop

```bash
xi bridge
```

Then in the [level editor](Zones-Level-Editor): load the zone, Events tab → Timeline →
Load Cutscene → pick the event.

Restarting the bridge needs a hard refresh (**Ctrl+Shift+R**) in the browser — the
WebSocket stays pinned to the old process otherwise.

## Honest status

| Task | Works? |
|---|---|
| Decompile any retail cutscene to JSON | Yes |
| Recompile it byte-exact | Yes — proven across all 293 retail zones |
| Edit a decompiled cutscene and recompile | Yes |
| Author a new dialogue event | Yes — [Author dialogue](Events-Author-Dialogue) |
| Author an arbitrary new cutscene from scratch | Possible, least-travelled path |

Start from a decompiled retail scene wherever you can.

## Next

* [Decompile and recompile](Events-Decompile-and-Recompile)
* [Author dialogue](Events-Author-Dialogue)
