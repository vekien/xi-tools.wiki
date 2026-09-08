# Zones: The Level Editor

**[xi-zone-editor](https://github.com/vekien/xi-zone-editor)** — a browser-based 3D
level editor for FFXI zones. It loads a zone, renders it, and lets you move things
around with a mouse instead of typing coordinates in radians.

It's a separate repo. `xi-tools` provides the backend it talks to.

## Running it

```bash
xi bridge
```

Then open the editor. It connects over WebSocket at `ws://127.0.0.1:8777/ws`.

| Option | Default | Meaning |
|---|---|---|
| `--host` | `127.0.0.1` | Bind address |
| `--port` | `8777` | Bind port |
| `--idle-secs` | `90` | Exit after this long with no clients connected |

The bridge shuts itself down when you close the editor, so leaving it running isn't a
problem.

## What it's good at

| Task | Editor | CLI |
|---|---|---|
| Move / rotate / scale a prop | **Best** — drag it | `object set-placement` |
| Copy/paste a prop | **Best** | `object clone` |
| Delete | **Best** — click it | `object delete` |
| Copy a prop **from another zone** | **Best** — browse and drag | `object import` |
| Drop in a GLB from disk | Yes | `object import` |
| Move / add / remove VFX | **Best** — see it light up | `xi fx set` / `copy` / `delete` |
| Place point lights | **Best** | — |
| Edit mesh geometry | No | `zone import` / `object replace` |
| Bulk scripted changes | No | CLI |

Anything positional is faster in the editor. Anything that changes the actual meshes
is a DCC round-trip.

## Getting your changes back into the DAT

Two export buttons, two workflows.

**Changes ▸ Export JSON** → one change-set, applied in one command:

```bash
xi zone import-json zone-changes.json
xi zone import-json zone-changes.json --dry-run
```

**Changes ▸ Export Commands** → `zone-changes.commands.txt`, every change as an
individual CLI command you can read, edit, or run one at a time:

```
xi object set-placement ROM/1/41 block03 --pos ... --rot ... --scale ...
xi object clone ROM/1/41 gaitou01 --pos ...
xi object delete ROM/1/41 hasi
xi fx set ...
```

The second is useful for reviewing what the editor actually decided to do, and for
committing a change as reproducible commands.

Full detail on the change-set: [Apply editor changes](Zones-Editor-Changes).

## Other things it drives

The bridge exposes more than zone geometry, so the editor also handles:

* **New Zone** — lists your template bundles by label. See
  [Create a new zone](Zones-New-Zone).
* **Custom NPCs** browser — registers baked NPC models into a zone. See
  [Bake an NPC costume](Dats-Bake-an-NPC-Costume).
* **Title Screen** — offered when the open zone appears in the login-screen flythrough.
  See [Change the opening zone](Title-Change-the-Opening-Zone).
* **Cutscene authoring** — the "Anim" dropdown lists a model's schedulable routines.
  See [What is a schedule](Anim-What-Is-a-Schedule).

## Gotchas

**"It looks right in the editor but it's invisible in game."** The editor's loader walks
the whole file; the game's loader stops at the zone's terminator. A section spliced past
that point is dead space. `import-json` inserts ahead of the terminator — confirm with:

```bash
xi zone import-json zone-changes.json --debug
```

Look for `all imported sections precede terminator: PASS`.

**Animation preview only plays the first clip** of a chained routine. The full chain
runs in game.

**Stale dropdowns** after a CLI change — hard-refresh with **Ctrl+Shift+R** so the
editor re-fetches from the bridge.

**No server database?** Bake the offline NPC fallback the editor falls back to:

```bash
xi server npc-snapshot
```

## Next

* [Apply editor changes](Zones-Editor-Changes)
* [Add a prop to a zone](Objects-Add-a-Prop)
