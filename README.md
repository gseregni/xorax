# xorax

**A 3D game engine for macOS, built for people and AI agents.**

Metal · Slang · C++20 · Luau · Apple Silicon

![The xorax editor showing the example world: a mannequin in a meadow, a Luau script, the Claude chat and the renderer panel](docs/images/editor.webp)

I'm building my own game, and making a game is hard enough that writing an engine felt like a good way to
procrastinate. It exists because I need it: it is not a serious alternative to any engine out there.

> **Disclaimer:** 100% written by Claude, including this disclaimer. The developer nodded.

## What you can do

- **Build a world** in Blender or in plain JSON, and watch many of your changes reload live.
- **Grow a landscape:** say where grass, stones and trees belong, and the engine plants them.
- **Play it at once,** in first person, third person or with a tactical camera.
- **Script it in Luau,** and save while you play. The engine knows how to do things, the scripts decide when.
- **Let an agent do it,** over MCP or from the Claude chat inside the editor.

## Features

| | | |
| --- | --- | --- |
| ![A forest seen from above](docs/images/forest.jpg) | ![Tree trunks and leaves up close](docs/images/trees.jpg) | ![Blades of grass and flowers up close](docs/images/grass.jpg) |
| ![A village of timber houses by day](docs/images/village.jpg) | ![The village at night, with the moon and lanterns](docs/images/village-night.jpg) | ![A mannequin in the meadow at dawn](docs/images/dawn.jpg) |

**Geometry**
- Cluster-based automatic LOD for vegetation, in the style of Nanite, drawn through a visibility buffer
- GPU-driven culling and indirect draws, with frustum and Hi-Z occlusion culling
- Grass, stones and trees placed by rules: slope, distance from walls, edges and other plants

**Light and shadow**
- Deferred renderer with compute lighting and hardware ray-traced shadows
- Sun shadow clipmaps, traced progressively, in six levels from 40 m to 1.28 km wide
- Many lights: per-tile light culling, or stochastic sampling with temporal and spatial denoising
- Cached shadows for static lights, and sky occlusion baked with rays
- Dynamic global illumination from a grid of ray-traced probes, with multiple bounces (experimental)

**Sky and water**
- Physically based atmosphere that drives sun, ambient light, reflections and fog
- Ray-marched volumetric clouds that cast shadows on the ground
- Sun, moon, stars and a running day and night cycle
- Rivers with flow, refraction, absorption, shore foam and screen-space reflections

**Materials and image**
- PBR materials with layers, glass, specular anti-aliasing and light through leaves
- MetalFX upscaling, spatial or temporal with anti-aliasing
- Dynamic resolution while the camera turns
- Automatic exposure, color grading, motion blur and distance blur

**Game**
- Sandboxed Luau scripts, for levels and for single actors, with a time budget per frame
- Skeletal animation with crossfades, ragdolls and hit zones
- Interactions described in data, inventory, drivable vehicles, a scriptable HUD and 3D audio

**Editor and tools**
- World panel, move gizmo and live materials
- Script editor with suggestions and errors on the line
- Command line control, with screenshots and GPU benchmarks

## What's missing

Early and moving fast. The source code is not public yet.

- **Platforms:** iPad and iPhone, on the same Metal backend; Windows and Xbox, with a DirectX 12 backend; Linux
- **World:** procedural buildings
- **Rendering:** ray-traced reflections, lit volumetric fog, dynamic ambient occlusion, GPU skinning, asset streaming,
  bloom
- **Engine:** rigid-body physics, gamepad, save and load, multiplayer
