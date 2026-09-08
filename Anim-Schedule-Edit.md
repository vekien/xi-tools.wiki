# Anim: Edit a Schedule

Retune a routine that already exists. No re-cloning, no clip needed.

```bash
xi anim schedule edit rom10/25/40 tlk0 --blend 15
xi anim schedule edit rom9/25/40 tlk0 --loops 1
```

Only the fields you pass change.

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

`copy` is a byte-identical clone under a new tag — only the section name changes. Now
you can tune `tlk1` without losing `tlk0`.

## Works on retail routines too

This is byte-surgical — small writes at fixed offsets, section size unchanged. So it
works on **any** routine, including the model's own retail ones (`ati0`, `dead`,
`ssit`). Handy for making a stock animation blend better without touching its clip.

## Limits

**A chained routine** (several clips in sequence) accepts blend edits, applied to all
of them, but refuses `--dur`, `--loop` and `--loops` — those are per-command and
ambiguous across a chain. Re-run [`schedule create`](Anim-Schedule-Chain) instead.

**A routine that only links a sub-routine** has no play command to edit. Edit the
linked routine instead.

## Next

* [Chain Clips in One Schedule](Anim-Schedule-Chain)
* [What Is a Schedule?](Anim-What-Is-a-Schedule)
