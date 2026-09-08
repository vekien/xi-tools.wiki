# Dats: Add a Custom Entity

A monster, NPC or zone object — anything with its own skeleton.

**Prerequisite:** [Expand Model and Gear IDs](FFXiMain-Expand-Model-and-Gear-IDs).

```bash
xi dats new
```

Pick **Entity (NPC / Monster / Object)**.

## What it asks

```
Enter path: projects/resources/entity/my_beast.DAT
Enter ROM folder: rom10/30
Enter Model ID: 20000
```

| Question | Answer |
|---|---|
| Source DAT | Your prebuilt entity DAT |
| Destination DAT | Where it lands in the ROM tree |
| Model ID | **15,000-30,000**. Default often starts around 20,000 as a buffer |

The floor is 15,000. Below that you're in retail's range.

## The math

```
file_id = model_id + 98,239
```

So model id 20,000 lands at file id 118,239. You never type the file id — this is just
so the numbers in the output make sense.

## Monster, NPC or object?

There's no difference at this level. All three share the same id space and the same DAT
format. The distinction only exists in the server database and zone scripts —
`mob_pools`, `npc_list`, and event scripts.

So this page covers all of them. What varies is what you do afterwards on the server.

## Build

```bash
xi dats build --project my_beast --dry-run
xi dats build --project my_beast
```

## Then register it

Placing the model makes it exist. Making it appear in a zone is server-side work —
use the level editor's Custom NPCs browser, or the custom-npc registry.

## Don't have a DAT yet?

* Editing an existing model: [Custom Mesh End-to-End](Models-Custom-Mesh-End-to-End)
* Building an NPC from a race and gear: [Bake an NPC Costume](Dats-Bake-an-NPC-Costume)

## Next

* [Build a Project](Dats-Build-a-Project)
