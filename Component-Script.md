# Script

The `Script` component represents a Lua script instance attached to an entity. It controls execution state and script source.

---

## Properties

### `isValid`

```lua
script.isValid
```

Returns whether the script component is valid.

#### Returns
```lua
boolean
```

---

### `fileName`

```lua
script.fileName
```

Gets or sets the script file attached to the entity.

#### Type
```lua
string
```

#### Example
```lua
script.fileName = "player.lua"
```

---

### `enabled`

```lua
script.enabled
```

Enables or disables script execution.

#### Type
```lua
boolean
```

#### Example
```lua
script.enabled = false
```

---

## Example Usage

```lua
local script = entity.script

script.enabled = true
script.fileName = "enemy_ai.lua"
```