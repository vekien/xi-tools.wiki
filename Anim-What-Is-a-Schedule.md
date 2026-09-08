# Anim: What Is a Schedule?

Read this once before touching the other schedule pages.

## The problem

You import a clip called `tlk`. It's in the DAT. It doesn't appear in the cutscene
author's "Anim" dropdown, and nothing you do makes the NPC play it.

That's not a bug. A cutscene fires animation with a 4-character **action tag**, and
the client only ever schedules **routines** — never raw clips. A survey of nine zones
of retail event DATs found routine tags exclusively (`clp0`, `tlk0`, `dead`, `sit2`),
never a bare clip id like `at00`.

```
anim import    → adds the tlk CLIP      ← plays nothing on its own
anim schedule  → adds the tlk0 ROUTINE  ← what a cutscene can actually fire
```

A **schedule** (routine) is a tiny wrapper: play this clip, for this long, this many
times, fading in over this many frames. Wrapping the clip is what makes it selectable
and playable.

## Loop is baked in

There's no loop toggle in the editor because looping isn't a property of the clip —
it's a property of the routine. You set it when you create the schedule, or patch it
afterwards with `schedule edit`.

| Setting | Meaning |
|---|---|
| `--loop` (default) | Play forever, until the cutscene issues the next action |
| `--no-loop` | Play once, hold the last frame |
| `--loops N` | Play N times, then hold. `0` is forever |

## Blend is the crossfade

`--blend N` is the client's own animation blending, in frames at 30/sec. It fades
**into** the clip from whatever was playing, and **out** of it at the end.

| Value | Feel |
|---|---|
| `0` | Hard snap |
| `8-10` | Snappy — retail attack routines |
| `15` | The default |
| `20` | Slow fade — retail `dead` |

Split the two sides if you want:

```bash
--blend 8 --trans-out 20      # snappy entry, slow release
```

**If your custom clip POPS instead of blending**, this is why. The routine is cloned
from one of the model's existing routines, and snap-style donors like `corp` and
`gurd` carry `0/0` on purpose. Set `--blend` explicitly.

## The four commands

| Command | Use |
|---|---|
| [`schedule list`](Anim-Schedule-List) | See what the dropdown will show |
| [`schedule add`](Anim-Schedule-Add) | Wrap one clip in a routine |
| [`schedule edit`](Anim-Schedule-Edit) | Retune blend / loops on an existing routine |
| [`schedule create`](Anim-Schedule-Chain) | Chain several clips in one routine |

## After any schedule change

Hard-refresh the editor with **Ctrl+Shift+R** so it re-fetches the routine list.
Otherwise your new tag won't appear in the dropdown.

## Next

* [Add a Schedule](Anim-Schedule-Add)
