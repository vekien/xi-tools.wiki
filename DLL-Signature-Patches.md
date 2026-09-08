# DLL: Signature Patches

An address `.patch` breaks the moment the client updates — every offset moves. A
**`.sigpatch`** locates each edit by the surrounding code instead, so it survives.

## Convert an address patch

```bash
xi dll ffximain sig-gen \
  --unpacked FFXiMain_unpacked.dll \
  --patch docs/ffximain/ffximain_inventory.patch \
  --output ffximain_inventory.sigpatch
```

| Option | Meaning |
|---|---|
| `--unpacked PATH` | The unpacked build the `.patch` was authored against. **Required** |
| `--patch PATH` | Address patch to convert. **Required** |
| `--output PATH` | Output `.sigpatch` (JSON). **Required** |

**`--unpacked` must be the exact build the patch targets** — its `expect` bytes have to
match, or the generator can't find the code to fingerprint.

## Apply it

```bash
xi dll ffximain sig-apply --unpacked NEW_unpacked.dll --sig ffximain_inventory.sigpatch --dry-run
xi dll ffximain sig-apply --unpacked NEW_unpacked.dll --sig ffximain_inventory.sigpatch --output NEW_patched.dll
```

| Option | Meaning |
|---|---|
| `--unpacked PATH` | Unpacked DLL to patch. **Required** |
| `--sig PATH` | The `.sigpatch`. **Required** |
| `--output PATH` | Output. Default: overwrite `--unpacked` |
| `--dry-run` | Report only, write nothing |

Works on **any** unpacked build — that's the point.

## When to use which

| | `.patch` | `.sigpatch` |
|---|---|---|
| Locates edits by | Fixed address | Code signature |
| Survives a client update | No | Usually |
| Authoring | Direct | Generated from a `.patch` |
| Failure mode | Mismatched `expect` bytes, refuses | Signature not found, refuses |

Both are all-or-nothing — a failure writes nothing.

Author against a known build with a `.patch`, then generate a `.sigpatch` so the change
can be re-applied after the next update.

## Full workflow

```bash
xi dll ffximain unpack --output old_unpacked.dll
xi dll ffximain sig-gen --unpacked old_unpacked.dll --patch mypatch.patch --output mypatch.sigpatch

# after a client update
xi dll ffximain unpack --output new_unpacked.dll
xi dll ffximain sig-apply --unpacked new_unpacked.dll --sig mypatch.sigpatch --dry-run
xi dll ffximain sig-apply --unpacked new_unpacked.dll --sig mypatch.sigpatch
xi dll ffximain pack --template "FFXiMain.dll" --unpacked new_unpacked.dll --output "FFXiMain.dll"
```

The repo ships `docs/ffximain/ffximain_inventory.sigpatch` alongside the address patch —
that pair is the worked example.

## Next

* [Unpack and pack](DLL-Unpack-and-Pack)
* [Expand inventory to 120](FFXiMain-Expand-Inventory-to-120)
