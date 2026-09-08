# Anim: Edit a Schedule

Retune a routine that already exists. No re-cloning, no clip needed.

```bash
xi anim schedule edit <dat> <tag> [options]
```

```bash
xi anim schedule edit rom9/25/40 tlk0 --blend 5
xi anim schedule edit rom9/25/40 tlk0 --loops 28
```

## The two arguments

| Argument | What it is |
|---|---|
| `<dat>` | ROM-relative path or file path — `rom9/25/40`, `.DAT` optional |
| `<tag>` | The **routine tag**, exactly **4 characters** |

`tlk0` is a tag, not a filename. It's the 4-character name of the routine inside the
DAT — the same string a cutscene fires with `SetAction`, and the same string the
editor's "Anim" dropdown lists.

**Where the trailing digit comes from.** Tags are always 4 characters. A 3-letter name
gets slot-numbered rather than space-padded, because the padded form breaks exact tag
matching in the editor:

```
tlk   ->  tlk0
sit   ->  sit0
ati0  ->  ati0     (already 4, already ends in a digit — used as-is)
dead  ->  dead     (already 4)
```

So the clip you imported as `tlk` is scheduled under the routine `tlk0`. A longer name
is **silently truncated** to 4 characters — `specialmove` becomes `spec`, with no
warning. Check what you actually got with `schedule list`.

Run `xi anim schedule list <dat>` to see the exact tags in a DAT.

## Options

| Option | Description |
|---|---|
| `--blend N` | Crossfade in **and** out, in frames (30/s). Shorthand for `--trans-in N --trans-out N`. `0` = hard snap |
| `--trans-in N` | Crossfade **into** the clip only. Overrides `--blend` for the in side |
| `--trans-out N` | Crossfade back **out** only. Overrides `--blend` for the out side |
| `--loop` / `--no-loop` | Loop forever, vs play once and hold. Overridden by `--loops` |
| `--loops N` | Exact play count. `0` = forever, `N` = play N times then hold |
| `--dur N` | Playback window |

**Anything you don't pass keeps its current value.** Passing nothing at all is an
error, not a no-op.

## Change the crossfade

```bash
xi anim schedule edit rom9/25/40 tlk0 --blend 5          # snappier
xi anim schedule edit rom9/25/40 tlk0 --trans-out 20     # keep the entry, slow the release
```

## Change the looping

```bash
xi anim schedule edit rom9/25/40 tlk0 --loop             # forever
xi anim schedule edit rom9/25/40 tlk0 --no-loop --dur 60 # once, then hold
xi anim schedule edit rom9/25/40 tlk0 --loops 28         # 28 times, then hold
```

## Fork before you experiment

```bash
xi anim schedule copy rom9/25/40 tlk0 tlk1
xi anim schedule edit rom9/25/40 tlk1 --loops 1 --blend 8
```

`copy <dat> <src_tag> <dst_tag>` is a byte-identical clone under a new tag — only the
section name changes. Tune `tlk1` without losing `tlk0`.

## Works on retail routines too

Byte-surgical — small writes at fixed offsets, section size unchanged. So it works on
**any** routine, including the model's own retail ones (`ati0`, `dead`, `ssit`).
Useful for making a stock animation blend better without touching its clip.

## Limits

**A chained routine** (several clips in sequence) accepts blend edits, applied to all
of them, but refuses `--dur`, `--loop` and `--loops` — those are per-command and
ambiguous across a chain. Re-run [`schedule create`](Anim-Schedule-Chain) instead.

**A routine that only links a sub-routine** has no play command to edit. Edit the
linked routine instead.

## Next

* [Chain Clips in One Schedule](Anim-Schedule-Chain)
* [What Is a Schedule?](Anim-What-Is-a-Schedule)
