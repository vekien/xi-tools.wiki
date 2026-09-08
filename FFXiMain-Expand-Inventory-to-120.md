# FFXiMain: Expand Inventory to 120

Give every storage container 120 real slots instead of retail's 80.

This is a **client-side** patch. The server and database are already set to 120 — the
client was the last piece that still believed in 80.

## Four commands

```bash
# 1. Unpack the retail client DLL to a valid PE
xi dll ffximain unpack --output FFXiMain_unpacked.dll

# 2. Dry run — confirm all 183 edits match a clean unpack
xi dll ffximain patch --unpacked FFXiMain_unpacked.dll --patch docs/ffximain/ffximain_inventory.patch --dry-run

# 3. Apply for real
xi dll ffximain patch --unpacked FFXiMain_unpacked.dll --patch docs/ffximain/ffximain_inventory.patch --output FFXiMain_patched.dll

# 4. Re-pack against the original packed DLL
xi dll ffximain pack --template "FFXiMain.dll" --unpacked FFXiMain_patched.dll --output "FFXiMain.dll"
```

Expected output from step 3:

```
Edits           : 183
  applied       : 183
  already-patched: 0
  failed        : 0
```

## Rules

**Patch the unpacked DLL, never the packed one.** Unpack, patch, pack. The addresses
in the patch file are relative to the PE image base and get mapped through the section
table.

**All or nothing.** If any edit's expected bytes don't match, it reports the
mismatches and writes nothing.

**Safe to re-run.** Already-patched edits are skipped and reported, so applying twice
does no harm.

## When edits fail

```
  applied       : 170
  failed        : 13
```

Your `--unpacked` DLL isn't a clean unpack of the DLL this patch was authored against
— wrong client version, already partly edited, or the wrong module. Start from a fresh
unpack.

## Why this took 183 edits

Worth knowing before you try to write your own patch.

**The number 81 is encoded, not stored.** The client over-allocates each bag by one
sentinel row, so the stride everywhere is 81. But `index = bag*81 + slot` compiles to
shift and `lea` chains, not a literal `0x51` you can grep for.

**FFXiMain relocates, so absolute addresses are poison.** Its preferred base is
`0x10000000`, but polcore.dll already sits there, so the loader moves FFXiMain
elsewhere. Normally the PE relocation table fixes every absolute address — but
FFXiMain is POL1-packed, its `.text` is decompressed at load by the unpacker stub, and
the PE `.reloc` directory has **zero entries for `.text`**. Any absolute address you
inject is never fixed up. It writes to someone else's memory and you get an access
violation.

**The fix is what retail already does: object-relative addressing.** Keep a pointer to
the storage object in a register and address every slot as
`[obj_reg + index*4 + displacement]`. Displacements are constants baked into the
instruction, not relocation targets, so they survive any load base for free. Every
storage edit in the patch is either "shift this displacement" or "replace this
81-multiply with a 121-multiply."

Three subsystems needed patching together — storage, the server-to-client sync path,
and the UI window objects. Fixing one without the others gives you half-states like
"storage is 120 but the UI says 80".

## Reverting

Keep a copy of the original packed `FFXiMain.dll`. That's your only clean copy.

## Debugging a crash

```bash
xi dll ffximain crashdump --list
xi dll ffximain crashdump path/to/pol.exe.1234.dmp
```

Maps the faulting address back to `FFXiMain+offset`. Because the DLL relocates, the
raw address in a Windows Error Reporting log is module-relative — this handles that
for you.

## Full write-up

[docs/ffximain/inventory.md](https://github.com/vekien/xi-tools/blob/main/docs/ffximain/inventory.md)
— root cause analysis, the three dead ends, and the crash-driven method.

## Next

* [Expand Model and Gear IDs](FFXiMain-Expand-Model-and-Gear-IDs)
