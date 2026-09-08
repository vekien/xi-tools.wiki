# DLL: Unpack and Pack

The client DLLs are **POL1-packed** — `.text` is compressed on disk and decompressed at
load by a stub. To read or patch code you unpack, work, and repack.

## What targets exist

```bash
xi dll list
```

Known DLL targets and their resolved packed paths.

| Target | DLL | What it is |
|---|---|---|
| `ffximain` | `FFXiMain.dll` | The game client — world, inventory, net, render |
| `polcore` | `polcore.dll` | PlayOnline core |
| `app` | `app.dll` | |

## Unpack

```bash
xi dll ffximain unpack --output FFXiMain_unpacked.dll
xi dll polcore unpack --dll PATH --output misc/polcore_unpacked.dll
xi dll app unpack
```

Produces a valid PE you can load in Ghidra or IDA.

| Option | Meaning |
|---|---|
| `--dll PATH` | The packed DLL. Defaults to the first existing candidate |
| `--output PATH` | Where to write |

## Pack

```bash
xi dll ffximain pack --template "FFXiMain.dll" --unpacked FFXiMain_patched.dll --output "FFXiMain.dll"
xi dll polcore pack --template polcore.dll --unpacked polcore_patched.dll --output polcore.dll
xi dll app pack --template app.dll --unpacked app_patched.dll --output app.dll
```

| Option | Meaning |
|---|---|
| `--template PATH` | The **original packed** DLL — supplies the PE shell and POL1 stub |
| `--unpacked PATH` | The unpacked DLL whose `.text` gets recompressed |
| `--text-bin PATH` | Raw decompressed `.text` bytes, instead of `--unpacked` |
| `--output PATH` | Output packed DLL |
| `--verify` / `--no-verify` | Verify the result |

**`--template` is not optional in practice.** The packer reuses the original's PE shell
and stub — it doesn't build one.

## The rule

```
unpack  ->  patch  ->  pack
```

Never patch the packed DLL directly. Addresses in a `.patch` are relative to the PE
image base and get mapped through the section table of the **unpacked** file.

## Why relocation matters

FFXiMain's preferred base is `0x10000000`, but polcore already occupies it, so the loader
moves FFXiMain elsewhere. Because it's POL1-packed, the PE `.reloc` directory has **zero
entries for `.text`** — the stub applies its own relocation data.

So any absolute address you inject is never fixed up, and writes into someone else's
memory. Use object-relative addressing instead. The full story is in
[Expand inventory to 120](FFXiMain-Expand-Inventory-to-120).

## Keep a clean copy

Patching overwrites the live DLL. `FFXiMain.dll.base` is created on first patch — that
is your only clean copy once you've started.

## Next

* [Inspect a DLL](DLL-Inspect)
* [Signature patches](DLL-Signature-Patches)
* [Expand inventory to 120](FFXiMain-Expand-Inventory-to-120)
