# Welcome to the Tilky Engine Wiki

**Tilky Engine** is a sector-based 3D game engine and editor for building retro-style 3D games.

It is inspired by classic engines such as *Doom* and *Build Engine*, but it renders the world with modern hardware-accelerated 3D graphics. Levels are built from sectors, walls, floors, ceilings, sprites, decals, and entities instead of large freeform mesh scenes.

Tilky Engine is designed to provide a full workflow for making a game:

* Create a project
* Build levels visually
* Place entities
* Add textures, sprites, decals, audio, and scripts
* Test the game inside the editor
* Export the project as a standalone build

The engine currently uses **OpenGL** for rendering. Vulkan support is planned for the future.

---

# What Tilky Engine Is

Tilky Engine is not a general-purpose engine like Unity, Unreal, or Godot.

Its main focus is **sector-based 3D level design**. A map is built from connected rooms and spaces called sectors. Each sector can have its own floor height, ceiling height, textures, and connected walls.

This makes the engine especially suited for:

* Retro shooters
* Doom-like games
* Build Engine-style games
* Sprite-heavy 3D games
* Fast hand-made level design
* Compact indoor maps
* Stylized low-poly or retro 3D projects

Tilky Engine supports true 3D perspective, textured walls, floors, ceilings, billboards, sprites, decals, entities, collision, scripting, audio, and standalone exporting.

---

# How Levels Work

Tilky Engine levels are built using **sectors**.

A sector represents a playable space in the map. Sectors are connected together through walls and portals, allowing the player to move between rooms, corridors, platforms, and height changes.

A level can contain:

* **Sectors**
  Room-like spaces with their own floor and ceiling heights.

* **Walls**
  The boundaries of sectors. Walls can be textured and can also connect sectors together.

* **Floors and ceilings**
  Each sector has its own floor and ceiling surface.

* **Entities**
  Objects placed in the world, such as players, enemies, props, triggers, lights, or scripted objects.

This approach makes level creation more structured than a full mesh editor, while still allowing verticality, different room heights, stairs, platforms, and classic retro 3D layouts.

---

# Main Design Goals

## Fast Level Creation

Tilky Engine is built around quickly creating playable spaces. The sector workflow is intended to make it easy to block out rooms, connect areas, assign textures, and test the result without needing an external 3D modelling program.

## Retro 3D Aesthetic

The engine is designed for games that want the feel of classic 90s 3D engines while still using a modern rendering pipeline.

It is a good fit for projects using:

* Pixel-art textures
* Sprite-based enemies or objects
* Low-poly props
* Simple geometric environments
* Stylized lighting and atmosphere
* Doom-like or Build-like layouts

## Integrated Editor and Runtime

Tilky Engine includes both an editor and a runtime.

The editor is used to build the game. The runtime is used to play and test the game. The goal is to make the workflow direct: build something, press play, test it, then return to editing.

## Ease of Use

Tilky Engine aims to be easy to use without removing control from the developer.

The engine is intended to expose the important tools directly: map editing, entities, components, scripting, audio, testing, debugging, and exporting.

## Exportable Games

Projects can be exported into standalone builds, allowing games made with Tilky Engine to run outside the editor.

---

# Major Features

## Visual Level Editor

The editor allows you to create and edit maps visually.

Current editor features include:

* Wall editing
* Sector editing
* Entity placement
* Texture assignment
* Component editing
* UI editing
* Runtime testing
* Save & Play workflow
* Selection tools
* Debug visualization

## Sector-Based 3D Rendering

Tilky Engine renders sector maps in true 3D.

The renderer supports:

* Textured Walls
* Sloped floors and ceilings
* True-Room-Over-Room
* Sprites
* Decals
* UI

The engine currently uses **OpenGL** as its rendering backend.

## Entities and Components

Gameplay objects are represented as entities.

Entities can be given different components depending on what they need to do. For example, an entity may have a visual sprite, a collider, a rigidbody, an audio source, or a script.

This is how objects in the world are configured without hardcoding every object type into the engine.

Common entity features include:

* Transform
* Sprite
* Decal
* Camera
* Collider
* Rigidbody
* Player controller
* Audio source
* Custom Script

## Scripting

Tilky Engine supports scripting in [Luau](Luau), a typed, sandboxed language based on Lua, for custom gameplay behavior. The script editor checks types as you write and lists warnings and errors before you press Play.

Scripts can be attached to entities and used to define how objects behave during gameplay.

Scripting can be used for:

* Player behavior
* Enemy behavior
* Interactive objects
* Triggers
* Doors
* Pickups
* Game logic
* Runtime events

## Physics and Collision

Tilky Engine includes a custom lightweight physics and collision system designed around sector-based worlds.

It supports:

* Entity collision
* Rigidbody movement
* Gravity
* Floor and ceiling constraints
* Collider debugging
* Sector-aware movement
* Basic trigger and interaction logic

## Audio

Tilky Engine includes 3D audio support.

Audio sources can be placed in the world, and the listener follows the active camera or player. This allows sounds to behave spatially inside the level.

## Localization

Tilky Engine has localizations done by the community to allow for as many users as possible to enjoy it!

## Standalone Exporting

Tilky Engine projects can be exported into standalone builds.

The exporter packages the game runtime and project files so the game can be distributed and played outside the editor.

## Built-In Tracy Profiling

Tilky Engine includes built-in support for **Tracy profiling**.

When using a profiling-enabled build, the user can open the Tracy Profiler and immediately inspect engine performance without adding custom instrumentation or changing project settings.

Tracy can be used to inspect:

* Frame time
* Rendering cost
* Physics cost
* Collision cost
* Scripting cost
* Runtime update cost
* System bottlenecks

This makes it easier to understand where performance issues are coming from while working on a project.

For example, if a level starts running slowly, the user can open Tracy and check whether the problem is caused by rendering, scripts, physics, collision, or another runtime system.

---

# Basic Workflow

A typical Tilky Engine workflow looks like this:

1. **Create or open a project**
2. **Build a level using sectors and walls**
3. **Assign textures to walls, floors, and ceilings**
4. **Place entities in the world**
5. **Add components, scripts, audio, and gameplay logic**
6. **Use Save & Play to test the game**
7. **Debug and profile the project**
8. **Export the finished project as a standalone build**

---

# Who Tilky Engine Is For

Tilky Engine is mainly intended for developers who want to make retro-style 3D games with a focused toolset.

It is a good fit if you want to build:

* Retro FPS games
* Doom-like games
* Dungeon crawlers
* Sprite-based 3D games
* Experimental sector-based games
* Small standalone 3D projects
* Games with custom engine control

It may not be the best fit if you need:

* Large open-world terrain
* Advanced mesh-based scene editing
* Full physically based rendering
* Complex skeletal animation pipelines
* AAA-style asset workflows
* A general-purpose engine replacement for Unity or Unreal

# Suggested Wiki Pages

This wiki should eventually include:

* Textures and Materials
* Entities and Components
* Scripting
* Physics and Collision
* Audio
* UI Editing
* Localization
* Exporting a Game
* Troubleshooting
* Roadmap

# Tilky Wiki

Reference pages for everything you can place in a level and everything a Lua script can touch.

## Start here

- [Make a Doom-Style Game](Beginners-Guide) is a beginner's guide, with no programming. It goes from
  creating a project in the launcher to a level with doors and lifts, and on to exporting a game.
- [Getting Started with Scripting](Getting-Started-with-Scripting) walks you from an empty project to a working
  script, step by step.
- [Callback Functions](Callback-Functions) lists every function the engine calls on your
  scripts, when it calls it and in what order.
- [Directives](Directives): `@editor` / `@export` blocks for code only the editor or only the
  exported game gets, and `@define` for named values.
- [Classes](Classes): `class`, `inherits`, `new` and `super`, for objects with fields and
  methods, Java-style.

## World

| Page | What it is |
|---|---|
| [Entity](Entity) | Anything placed in a level: the player, an enemy, a pickup, a HUD label. It is a name, tags and a set of components. |
| [Sector](Sector) | A room: a 2D shape on the map with floors, ceilings and a light. Sectors can have scripts too. |
| [Wall](Wall) | One edge of a sector. It has a texture and a colour, and it can be a solid wall or an opening to the next sector. |

## Components

Components are what give an entity its behaviour. Add them in the entity inspector with
**Add Component**.

| Page | Inspector name | In short |
|---|---|---|
| [Transform](Transform) | Transform | Position, rotation and scale. Nearly every other component needs one. |
| [Sprite](Sprite) | Sprite | A flat image in the world: billboards and 4- or 8-direction sprites. |
| [Model](Model) | Model | A 3D model file (`.glb`, `.gltf`, `.obj`, ...). |
| [Flipbook](Flipbook) | Flipbook | Plays a sprite animation (`.fpk` file) on one of the entity's sprites or UI sprites. |
| [Audio Source](Audio-Source) | Audio Source | Plays a sound from the entity's position. |
| [Script](Script) | Custom Script | Attaches a script, written in [Luau](Luau). |
| [Player Controller](Player-Controller) | Player Controller | Built-in first-person movement and mouse look. |
| [Camera](Camera) | Camera | Where the game is rendered from. |
| [Collider](Collider) | Collider | A collision shape. It can also be a trigger volume. |
| [Rigidbody](Rigidbody) | Rigidbody | Velocity and gravity, so physics can move the entity. |
| [Pathfinder](Pathfinder) | Pathfinder | Walks the entity to a point or after another entity, Doom style. No baked paths. |
| [Monster AI](Monster-AI) | Monster AI | A Doom monster's brain: notices targets by sight and sound, decides when to attack and who to fight. |
| [Particle Emitter](Particle-Emitter) | Particle Emitter | Blood, sparks, smoke and splashes: hundreds of small images that aren't entities, and can leave stains. |
| [UI Transform](UI-Transform) | UI Transform | Where a UI element sits on screen. |
| [UI Sprite](UISprite) | Image | A picture on the HUD. |
| [UI Text](UIText) | Text | A text label on the HUD, in any `.ttf`/`.otf` font and size. |
| [UI Button](UIButton) | Button | Makes a UI element clickable: events, callbacks and hover/pressed looks. |

## Built-in Lua tables

Every script can use these globals without setting anything up.

| Page | In short |
|---|---|
| [Game](Game) | The level as a whole: find entities, find the sector at a point, raycasts. |
| [Input](Input) | Keyboard, mouse and the `Cursor` (locked or free). |
| [GameTime](GameTime) | `deltaTime`, `timeScale` (slow motion and pause), game time and the real-world clock. |
| [Audio](Audio-Table) | `Audio.PlayAt` and `Audio.Play2D`: sounds that play once, without an Audio Source. |
| [Saving and Loading](Saving-and-Loading) | `Saving`: values that stay when the game closes (progress, options, checkpoints). |
| [Invoke](Invoke) | `Invoke`, `InvokeReal`, `InvokeFrame`, `InvokeRepeating`: call a function later. |
| [Debug](Debug) | Print to the in-game console or write to the engine log. |
| [Global](Globals) | A table shared by every script, for game-wide state that survives level changes. |
| [mathT](mathT) | Maths helpers: clamping, interpolation, angles, random numbers, vector maths. |
| [Vector2, Vector3, Vector4](Vector) | Positions, directions and colours, with `+ - * /`. |
| [Renderer](https://github.com/BenBerke/Tilky-Engine/blob/main/docs/wiki/Renderer.md) | Post shaders, the vertex shader, shader values and fullbright. |

Besides these, a script also gets `entity` (or `sector` in a sector script) and Lua's standard
`math`, `string`, `table`, `bit32` and `utf8` libraries. `os`, `io` and coroutines are not available.

## More

- [Luau](Luau): the scripting language. Types, the script editor's warnings, what scripts can't do.
- [Rendering Settings](Rendering-Settings): a level's texture filtering, distance fade, wall shading, sky and
  particle limits, in **World Settings**.
- **Shaders (advanced):** [Shaders](https://github.com/BenBerke/Tilky-Engine/blob/main/docs/wiki/Shaders.md) is the overview: making, previewing, turning on and
  exporting them. Then [Post Shaders](https://github.com/BenBerke/Tilky-Engine/blob/main/docs/wiki/PostShaders.md), [Vertex Shaders](https://github.com/BenBerke/Tilky-Engine/blob/main/docs/wiki/VertexShaders.md) and
  [Shader Examples](https://github.com/BenBerke/Tilky-Engine/blob/main/docs/wiki/ShaderExamples.md).
- [`docs/sector.md`](Sector) is the full Sector scripting API. The [Sector](Sector) page
  here summarises it and explains what sectors are.
- [`docs/scripts/`](Example-Scripts) has ready-to-use example scripts: doors, lifts,
  pickups, enemy AI, UI and more.

## Conventions used on every page

- **Axes.** `x` and `z` are the ground plane and `y` is up. A 2D topdown view position is a `Vector2` whose
  `.y` is the world `z`.
- **Units.** Distances are map units. The default player is 12 units tall at the eyes and walks at
  46 units per second, so a doorway is about 40 units tall.
- **Colours.** Wall, floor, ceiling and sprite colours are `Vector4` with channels from `0` to `1`.
  A sector's `light` is a `Vector3` with channels from `0` to `255`.
- **Lists are 1-based**, as usual in Lua.
- **Read-only** in a table means scripts can read the value but not change it.

---

# License

Tilky Engine is distributed under the **Apache License 2.0**.

See the repository `LICENSE` file for details.
