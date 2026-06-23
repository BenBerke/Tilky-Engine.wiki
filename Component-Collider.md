# Collider

The `Collider` component defines the physical collision shape and interaction behavior of an entity.

---

## Enum

### `ColliderType`

```lua
ColliderType.Sphere
ColliderType.Box
```

Defines the shape of the collider.

---

## Properties

### `isValid`

```lua
col.isValid
```

Returns whether the collider is valid.

#### Returns
```lua
boolean
```

---

### `type`

```lua
col.type
```

Sets or gets the collider shape type.

#### Type
```lua
ColliderType
```

#### Example
```lua
col.type = ColliderType.Box
```

---

### `isActive`

```lua
col.isActive
```

Enables or disables collision detection.

#### Returns
```lua
boolean
```

---

### `isTrigger`

```lua
col.isTrigger
```

If true, collider acts as a trigger (no physical response).

#### Returns
```lua
boolean
```

#### Example
```lua
col.isTrigger = true
```

---

### `scale`

```lua
col.scale
```

Size of the collider.

#### Returns
```lua
Vector3
```

---

### `stepSize`

```lua
col.stepSize
```

Movement stepping resolution for collision checks.

#### Returns
```lua
number
```

---

## Example Usage

```lua
local col = entity.collider

col.type = ColliderType.Sphere
col.isTrigger = false
col.scale = Vector3(1, 2, 1)
```