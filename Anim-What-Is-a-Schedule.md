# Anim: What Is a Schedule?

Background for the other schedule pages.

## Clips vs routines

A cutscene fires animation with a 4-character **action tag**, and the client only
schedules **routines** — never raw clips. Retail event DATs use routine tags
exclusively (`clp0`, `tlk0`, `dead`, `sit2`), never a bare clip id like `at00`.

```
anim import    -> adds the tlk CLIP      plays nothing on its own
anim schedule  -> adds the tlk0 ROUTINE  what a cutscene can fire
```

A **schedule** (routine) is a wrapper: play this clip, for this long, this many times,
fading in over this many frames. An imported clip won't appear in the cutscene
author's "Anim" dropdown until it's wrapped.

## Loop is a property of the routine

Not of the clip. That's why the editor has no loop toggle — set it when you create the
schedule, or patch it later with `schedule edit`.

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

Split the two sides:

```bash
--blend 8 --trans-out 20      # snappy entry, slow release
```

**A custom clip that POPS instead of blending** has inherited `0/0` from its donor.
Routines are cloned from one of the model's existing routines, and snap-style donors
like `corp` and `gurd` carry `0/0` by design. Set `--blend` explicitly.

## The four commands

| Command | Use |
|---|---|
| [`schedule list`](Anim-Schedule-List) | See what the dropdown will show |
| [`schedule add`](Anim-Schedule-Add) | Wrap one clip in a routine |
| [`schedule edit`](Anim-Schedule-Edit) | Retune blend / loops on an existing routine |
| [`schedule create`](Anim-Schedule-Chain) | Chain several clips in one routine |

## After any schedule change

Hard-refresh the editor with **Ctrl+Shift+R** so it re-fetches the routine list.
Otherwise the new tag won't appear in the dropdown.

## Next

* [Add a Schedule](Anim-Schedule-Add)
