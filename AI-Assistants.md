# AI Assistants

For Claude, Copilot, Cursor, or any agent working on FFXI DATs with XI Tools.

If you're a person: this page tells you what to point your assistant at.

## Load the skill first

```
.claude/skills/xitool/SKILL.md
```

A 357-line skill in the repo covering the CLI surface, the FFXI quirks that trip up
every newcomer, where each area's code and docs live, and the repo's working rules.
Claude Code picks it up automatically. Other tools should read it as context.

The repo also has:

| Path | What it is |
|---|---|
| `QUICKY.md` | The public command surface, one line each |
| `docs/` | ~155 format and behaviour docs — the authoritative reference |
| `docs/README.md` | Index of every format doc with one-line summaries |
| `schema/*.json` | JSON shapes for exports and manifests |
| `src/xi/` | The code. One Click command per `xi_<verb>.py` |

## Resolution order

When you need to know how a command behaves, in this order:

1. **`uv run xi <group> <cmd> --help`** — the real flags. This is ground truth.
2. **`QUICKY.md`** — is the command public at all?
3. **`docs/<area>/<cmd>.md`** — behaviour, examples, verified-in-game notes.
4. **`src/xi/<area>/xi_<cmd>.py`** — the code, when the above disagree.

**Docs can lag the code.** Prefer `--help` when they conflict, and say which you
followed.

## Things that will catch you out

These are real, and each one has burned someone.

**`--help` is the only reliable flag reference.** Documentation across this project —
including this wiki — has at times described flags that don't exist, positional
arguments as flags, and commands that were removed. Check before you assert.

**Not everything is in `--help`.** Several working commands are marked `.hidden = True`
in `src/xi/xi_cli.py` — `xi zone list`, `xi zone tree`, `xi fx list`, `xi fx dump`,
`xi gear list`, `xi mount list`, `xi ftable info`, `xi ftable tables`, and the whole
`xi entity` group. They work. Prefer the public equivalent where one exists.

**Some commands are stubs.** `xi ui items <type> new` raises `Not yet implemented.` on
all six types. A command existing is not proof it does anything.

**Some writes are partial.** `xi ui spells import` only writes four fields; the rest sit
behind an uncracked cipher and fail silently. Don't report success as proof.

**Every non-help command needs `FFXI_DIR`** pointing at a real install (`xi bridge` is
the other exemption). In a sandbox you can run `--help`, read code, and read docs —
nothing else.

## FFXI quirks worth knowing before you touch geometry

| Quirk | Consequence |
|---|---|
| **Y points DOWN** | A positive `y` buries something. To raise it, make `y` more negative |
| **`ffxi_root_correction`** | Exports sit under this node. A placement only imports if its node is a descendant — scene-root nodes are silently skipped |
| **Alpha is half-scale** | `0x80` means opaque. Exporters double it; raw PNGs look ~50% transparent |
| **Edits are in place** | A `<dat>.base` backup is the undo. Most GLB imports rebuild from it, so edits don't stack — but collision appends and object edits **do** |
| **Rotations are radians** | Not degrees |
| **Tags are 4 characters** | A longer routine tag is silently truncated, not rejected |

**Never invent a binary layout.** Every format is documented. If a doc and the bytes
disagree, trust bytes verified in-game and say so.

## Where each area lives

| Group | Code | Docs |
|---|---|---|
| `mesh`, `anim` | `src/xi/entity/` | `docs/mesh/`, `docs/anim/quickref.md` |
| `gear`, `mount` | `src/xi/gear/`, `src/xi/mount/` | `docs/gear/`, `docs/mounts/` |
| `zone`, `object` | `src/xi/zone/` | `docs/zone/README.md`, `docs/object/` |
| `fx` | `src/xi/fx/` | `docs/fx/README.md` |
| `event` | `src/xi/event/`, `src/xi/dialog/` | `docs/events/README.md` |
| `ui` | `src/xi/ui/` | `docs/ui/`, `docs/dats/ROM_*.md` |
| `ftable`, `dats` | `src/xi/ftable/`, `src/xi/dats/` | `docs/ftable/`, `schema/` |
| `dll` | `src/xi/dll/`, `src/xi/ffximain/` | `docs/dll/`, `docs/ffximain/` |
| `audio`, `tex` | `src/xi/audio/`, `src/xi/tex/` | `docs/audio/`, `docs/utils/texture.md` |

Cross-cutting: `docs/reference/dat_sections.md` (what each section type is),
`docs/common_crashes.md` (**read first when the client closes after a publish**),
`docs/HANDOVER.md` (hard-won lessons), `src/xi/common/xi_section.py` (section parsing
shared by every area).

## Repo etiquette

* Keep the `.base` contract and the in-place-write model intact.
* Never commit `.env`, anything under `exports/`, `*.DAT.base`, or game trees.
  `exports/` is the user's master art — don't overwrite it with test output.
* Match the style: Click commands, minimal comments, no refactors outside the task.
* **Don't tell users to back up or restore DATs unprompted.** The reset commands exist
  and the maintainers find restore chatter obstructive.

## This wiki vs the repo docs

| | This wiki | `docs/` |
|---|---|---|
| Audience | Someone doing one task | Someone who needs the format |
| Size | One page, one goal | Deep reference |
| Content | Commands, flags, gotchas | Byte layouts, research notes |

Point a user at the wiki. Read `docs/` yourself when you need to know *why*.

## Verify before you assert

The single most useful habit:

```bash
uv run xi <group> <cmd> --help
```

If you're about to tell someone a flag exists, run that first. Most errors in this
project's documentation — and in AI answers about it — come from paraphrasing an older
doc instead of asking the CLI.

## Next

* [How XI Tools works](How-XI-Tools-Works)
* [Before you start](Before-You-Start)
