# Digit display

Four adjustable seven-bar digits with two dots between them for Blender, as on clocks and ovens.

![Four displays: 12:00 in green, 7:05 in red, 03:45 in blue, and one that is switched off](images/preview.jpg)

- **Shows any two numbers,** such as a time or a countdown
- **Unlit bars are there too,** so they can show faintly
- **Very light:** 30 flat faces
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Digit display.blend`, or append the **Digit display** object to your scene. Select it and change the settings in its **Digit display** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials. **Digits** and **Unlit** go with [LED display](https://github.com/StoryUniverseStudio/led-display).

The middle of the display is at the origin, and it faces the front. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Left number, Right number | The two numbers, from 0 to 99. The right one always has two digits |
| First zero | Shows 07:00 instead of 7:00 |
| Dots | The two between the numbers. Animate it to make them blink |
| On | Turns every light off |
| Digit height | The height of a digit. The whole display is about 3.4 times as wide |
| Slant | How far the top leans over |
| Digits, Unlit | Materials for the bars that are on and off |

**It's flat.** Put it about 0.05 mm in front of a dark, glossy window.

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "microwave-digits:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Microwave digits | 49 × 14.5 mm | Green on most ovens |
| Clock radio digits | 78 × 23 mm | With a time of 7:00 |
| Large clock digits | 170 × 50 mm | For a wall or a large clock |

## Where the design comes from

Seven-bar digits have looked much like this since the 1970s. The slant and the gaps are estimates from how they usually look.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The pictures use [LED display](https://github.com/StoryUniverseStudio/led-display).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
