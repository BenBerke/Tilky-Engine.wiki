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
