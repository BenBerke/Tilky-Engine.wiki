# Lua Entity Bindings

The `Entities` type exposes a script-side wrapper around engine entities. It allows Lua scripts to query entity validity and safely access attached components.

All component accessors return `nil` if the component does not exist on the entity.

---

## Entity Core

### `id`

```lua
local id = entity.id
```

Returns the internal entity ID.

#### Returns

```lua
number
```

---

### `isValid`

```lua
local valid = entity.isValid
```

Returns whether the entity is still valid in the scene.

#### Returns

```lua
boolean
```

---

## Components

Each component follows the same pattern:

- `hasX` → checks if component exists
- `x` → returns component or `nil`

---

## Transform

### `hasTransform`

```lua
local has = entity.hasTransform
```

### `transform`

```lua
local t = entity.transform
```

Returns the entity's transform component or `nil`.

#### Returns

```lua
Transform | nil
```

---

## Sprite

### `hasSprite`

```lua
local has = entity.hasSprite
```

### `sprite`

```lua
local s = entity.sprite
```

Returns sprite component or `nil`.

#### Returns

```lua
Sprite | nil
```

---

## Decal

### `hasDecal`

```lua
local has = entity.hasDecal
```

### `decal`

```lua
local d = entity.decal
```

Returns decal component or `nil`.

---

## Audio Source

### `hasAudioSource`

```lua
local has = entity.hasAudioSource
```

### `audioSource`

```lua
local a = entity.audioSource
```

Returns audio source component or `nil`.

---

## Script

### `hasScript`

```lua
local has = entity.hasScript
```

### `script`

```lua
local s = entity.script
```

Returns script component or `nil`.

---

## Player Controller

### `hasPlayerController`

```lua
local has = entity.hasPlayerController
```

### `playerController`

```lua
local p = entity.playerController
```

Returns player controller component or `nil`.

---

## Camera

### `hasCamera`

```lua
local has = entity.hasCamera
```

### `camera`

```lua
local c = entity.camera
```

Returns camera component or `nil`.

---

## Physics

### Collider

```lua
entity.hasCollider
entity.collider
```

### Rigidbody

```lua
entity.hasRigidbody
entity.rigidbody
```

---

## UI Components

### UI Transform

```lua
entity.hasUITransform
entity.uiTransform
```

### UI Sprite

```lua
entity.hasUISprite
entity.uiSprite
```

### UI Text

```lua
entity.hasUIText
entity.uiText
```

---

## Example Usage

```lua
if entity.hasTransform then
    local t = entity.transform
    print(t.position.x)
end

if entity.hasCamera then
    local cam = entity.camera
    print("Camera active")
end

if entity.hasRigidbody then
    entity.rigidbody:ApplyForce(Vector3(0, 10, 0))
end
```

---

## Notes

- All component access is **safe** (returns `nil` if missing).
- Always check `hasX` before using a component in performance-critical code.
- This wrapper is designed for scripting convenience, not raw ECS access.