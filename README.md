<img src="docs/images/logo.png" alt="XORAX logo" width="128">

# xorax

**A game engine for macOS, built for people and AI agents.**

Metal · Slang · C++20 · Luau · Apple Silicon

### [⬇ Download for macOS](https://github.com/gseregni/xorax/releases/latest)

![The xorax editor showing the example world: a mannequin in a meadow, a Luau script, the Claude chat and the renderer panel](docs/images/editor.webp)

I'm building my own game, and making a game is hard enough that writing an engine felt like a good way to
procrastinate. It exists because I need it: it is not a serious alternative to any engine out there.

> **Created by Giulio Seregni, written using Claude.** One had the ideas and the opinions, the other did the typing.

## Get started

You need a Mac with Apple Silicon and macOS 14 or later (hardware ray tracing needs an M3 or later).

1. Download the zip from the [latest release](https://github.com/gseregni/xorax/releases/latest) and unzip it.
2. Open **XORAX**. macOS blocks it the first time, because the app is not notarized by Apple: close the warning, then
   System Settings → Privacy & Security → **Open Anyway**.
3. Choose a world: a new one, one of yours or the example.

## What you can do

- **Build a world** from glTF models and plain JSON, and watch many of your changes reload live.
- **Grow a landscape:** say where grass, stones and trees belong, and the engine plants them.
- **Play it at once,** in first or third person: walk, run, crouch, jump, pick things up and carry them.
- **Script it in Luau,** and save while you play. The engine knows how to do things, the scripts decide when.
- **Let an agent do it,** over MCP or from the Claude chat inside the editor (needs the
  [Claude Code](https://claude.com/claude-code) CLI).

## Features

| | | |
| --- | --- | --- |
| ![A forest seen from above](docs/images/forest.jpg) | ![Tree trunks and leaves up close](docs/images/trees.jpg) | ![Blades of grass and flowers up close](docs/images/grass.jpg) |
| ![A village of timber houses by day](docs/images/village.jpg) | ![The village at night, with the moon and lanterns](docs/images/village-night.jpg) | ![A mannequin in the meadow at dawn](docs/images/dawn.jpg) |

**Rendering**
- Deferred renderer with compute lighting and GPU-driven indirect draws
- Automatic LOD for vegetation, based on triangle clusters in the style of Nanite
- Frustum and Hi-Z occlusion culling
- Ray-traced shadows, many-light sampling with denoising, sun shadow clipmaps
- Dynamic probe-based global illumination (experimental)
- PBR materials, water, glass, MetalFX upscaling

**World**
- Physically based atmosphere, sun, moon and volumetric clouds, with a running day and night cycle
- GPU-driven grass, stones and trees, with wind and materials you can edit live
- Rivers, and terrain made of pieces you can move

**Game**
- Game modes in a JSON file: speeds, jump, reach and keys
- Cameras in the level or made by scripts, each with its own exposure, blur and colour grading
- Skeletal animation with crossfades, crouch and jump clips
- Props described in data: each one says if it can be taken, lit or used
- Scriptable HUD, 3D audio and nature ambience

**Editor**
- World panel, move gizmo, live material and renderer settings
- Script editor with suggestions and errors on the line
- Command line control, screenshots and GPU benchmarks

## What's missing

Early and moving fast. The source code is not public yet.

- **Platforms:** Windows, with a DirectX 12 backend
- **Game:** AI and combat, save and load, menus, gamepad, multiplayer, swimming, doors, rigid-body physics
- **World:** procedural buildings
- **Rendering:** ray-traced reflections, lit volumetric fog, asset streaming, GPU skinning, dynamic ambient occlusion,
  bloom and depth of field

## License

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0 (`LICENSE.md` in the download). For any
commercial use, write to [info@nexfabri.com](mailto:info@nexfabri.com).
