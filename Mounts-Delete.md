# Mounts: Delete a Mount

```bash
xi mount delete 50
xi mount delete 50 --dry-run
```

Removes the whole record, not just the model:

* Zeros the file-table entry
* Clears the EN/JP name and help strings
* Clears the key-item strings
* Emits the server cleanup

## Retail ids are refused

Ids **0–38** need `--force`. Don't, unless you have a reason and a backup — those are
the 39 mounts the game ships with.

## Undoing a package instead

If the mount was created through a project, undo it that way rather than deleting by id:

```bash
xi dats undo cyakko
```

That also removes the manifest and the placed DATs, so the project is genuinely gone
rather than half-reverted.

## After deleting

The slot shows as free again in:

```bash
xi mount json
```

Players who were granted the key item still have it set server-side — the key item is
`3072 + id` and lives in the character's data, not the client. Clear it with the emitted
server cleanup or the id will be re-used by whatever you put in that slot next.

## Next

* [How mounts work](Mounts-How-They-Work)
* [List and export mounts](Mounts-List-and-Export)
