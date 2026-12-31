# Digit display: notes for AI agents

Four adjustable seven-bar digits with two dots between them for Blender, as on clocks and ovens. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Digit display.blend", link=False) as (src, dst):
    dst.objects = ["Digit display"]
piece = dst.objects[0]
bpy.context.scene.collection.objects.link(piece)

modifier = piece.modifiers["Digit display"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Left number"]).value = 7
getattr(modifier.properties.inputs, ids["Right number"]).value = 5
getattr(modifier.properties.inputs, ids["First zero"]).value = True
piece.update_tag()
```

## What to rely on

- **Origin:** the middle of the display. It faces -Y and is flat, at Y = 0.
- **Width:** about 3.4 × **Digit height** at the default slant.
- **Material slots:** `Digits`, `Unlit`. **UVs:** `UVMap`, in metres.
- **It has no Detail setting,** because it only has 30 faces.
- **[Alarm clock](https://github.com/StoryUniverseStudio/alarm-clock) links to this,** so look at that after a change here.
- Units are metres.

## Known traps

- **The faces are open on purpose.** In a recipe, give the piece `"open": true`.
- **It shows numbers, not times.** For a 12-hour clock, work out the hour first.

## Change it

The script is `digit-display/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Check 0, 7, 12 and 99 on the left, 0 and 59 on the right, and with it off.
