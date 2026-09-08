# Anim: List Animations

See every animation track in a DAT — name, frame count, joints, duration.

```bash
xi anim list rom9/25/40
```

As JSON:

```bash
xi anim list rom9/25/40 --json
xi anim json rom9/25/40
```

## Common track names

| Name | Clip |
|---|---|
| `idl` | Idle |
| `wlk` | Walk |
| `run` | Run |
| `tlk` | Talk |
| `dead` | Death |
| `sit` | Sit |
| `at00`, `atf0` | Attack |
| `poi` | Emote (point) |

Short custom names store padded — `tlk` becomes `tlk0` in the file, and `--anim tlk`
finds it either way.

## Weapon-skill animations

```bash
xi anim ws 259
```

Resolves a weapon-skill animation number (the one in `weapon_skills.animation`) to
the motion DAT for each race.

```bash
xi anim ws
```

With no number, dumps the per-race weapon-skill bank tables from `FFXiMain.dll`.

**Don't compute `base + N` past 255.** Animations 0-255 go through the primary bank,
256-271 through the extended bank. The client doesn't treat them as one range.

## A track with 0 frames

Some idles genuinely have no keyframes. Exporting one gives you an armature with
nothing to edit — pick a different track or keyframe it from scratch.

## Next

* [Export an Animation](Anim-Export)
* [List Schedules](Anim-Schedule-List) — what a cutscene can actually play
