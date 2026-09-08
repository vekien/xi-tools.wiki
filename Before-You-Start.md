# Before You Start

Read once, then forget about it.

## The command is `xi`

```bash
xi ui tex sx ROM/119/50.DAT
```

Working from a source checkout instead of an install? Prefix with `uv run`:

```bash
uv run xi ui tex sx ROM/119/50.DAT
```

Every page here uses the bare `xi` form. They are the same command.

## Paths

Most commands take a **ROM-relative** path, resolved against `FFXI_DIR` from your
`.env`:

```bash
xi mesh export ROM/351/102        # trailing .DAT is optional
xi anim list rom9/25/40           # case doesn't matter
```

A full file path works anywhere a ROM path does.

## The pivot folder

If you run a client with an XIPivot override folder, that copy is the one the game
actually loads. Two ways to hit it:

```bash
# per command
xi ui tex sx ROM/119/50.DAT --ffxi "D:\path\to\DATs\catseyexi"

# or just pass the full path
xi ui tex si "D:\path\to\DATs\catseyexi\ROM\119\50.dat"
```

Editing the base install when the client reads the pivot is the single most common
reason a change "does nothing".

## Backups happen automatically

Commands that rewrite a DAT keep a `.base` copy next to it the first time they run,
and rebuild from it on every later run. To undo, restore the `.base` file.

`xi ftable reset` restores the lookup tables. `FFXiMain.dll.base` is your clean DLL.

## Paths with `%VARS%` in the examples

Some pages set a variable first so the commands stay short:

```bash
set DAT50=D:\cexi\catseyexi-client\Ashita\polplugins\DATs\catseyexi\ROM\119\50.dat
xi ui tex sx %DAT50%
```

That's Windows `cmd` syntax. On PowerShell use `$DAT50 = "..."` and `$DAT50`.

You can also drop a whole page of commands into a text file and run it in one go:

```bash
xi run myscript.txt
```
