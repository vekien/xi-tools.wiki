# DLL: Inspect

## Gear model groups

```bash
xi dll ffximain gear-groups
xi dll ffximain gear-groups --race HumeFemale --slot body
xi dll ffximain gear-groups --json > groups.json
```

Lists the per-race, per-slot gear model groups baked into `FFXiMain.dll`.

**Each (race, slot) has 6 groups**, walked cumulatively: model id `N` lands in the group
where `cum_start <= N <= cum_end`, resolving to `base_fid + (N - cum_start)`.

This is the read-only counterpart to
[`gear-patch`](FFXiMain-Expand-Model-and-Gear-IDs), which widens the top group so high
custom model ids resolve. Run this before and after to see what changed.

## Dump the decompressed code

```bash
xi dll ffximain text-dump
xi dll ffximain text-dump --dll PATH --output-dir research/
```

Decompresses POL1 to `pol_decompressed.bin` and `pol_decompressed.txt`.

For string hunting and grepping the binary — a quicker first look than loading it into a
disassembler.

## Read a crash

```bash
xi dll ffximain crashdump --list
xi dll ffximain crashdump path/to/pol.exe.1234.dmp
```

Maps the faulting address back to `FFXiMain+offset`.

**This matters because the DLL relocates.** The address in a Windows Error Reporting log
is module-relative, not absolute, so reading it straight will send you to the wrong
place.

## What's available

```bash
xi dll list
```

## Next

* [Unpack and pack](DLL-Unpack-and-Pack)
* [Signature patches](DLL-Signature-Patches)
