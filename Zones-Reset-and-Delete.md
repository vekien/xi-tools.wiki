# Zones: Reset or Delete a Zone

## Undo every edit

```bash
xi zone reset ROM/1/41
xi zone reset ROM/1/41 --dry-run
```

Restores the DAT from the `<dat>.base` backup the first edit created. You're back to
original game data.

Most zone commands **layer** — re-running stacks more changes — so `reset` is the clean
way to start over rather than trying to reverse edits one at a time. It undoes object
edits, editor change-sets, collision and placements alike.

## Delete a custom zone

```bash
xi zone delete 403
xi zone delete 403 --dry-run
```

| Option | Description |
|---|---|
| `<zone_id>` | The zone id. Must be **≥ 400** |
| `--dry-run` | Show what would happen without writing |
| `--apply-db` / `--no-apply-db` | Whether to apply the database changes |

Deletes the DAT, zeros its file-table entry, and prints the server SQL to run.

**Only custom zones.** Retail ids are refused — use `reset` on those.

## Which one do I want

| Situation | Command |
|---|---|
| Retail zone you edited and want back to stock | `xi zone reset` |
| Custom zone you want gone entirely | `xi zone delete` |
| Custom zone you want back to its template state | `xi zone reset` |

## Related resets

```bash
xi ftable reset      # every custom file-id registration, not just zones
```

That one is much bigger — it reverts custom gear and entities too. See
[Expand model & gear IDs](FFXiMain-Expand-Model-and-Gear-IDs).

## Next

* [Create a new zone](Zones-New-Zone)
* [Import a zone](Zones-Import)
