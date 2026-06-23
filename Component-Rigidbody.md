# Rigidbody

The `Rigidbody` component provides physics-based movement, forces, and simulation control for entities.

---

## Properties

### `isValid`

```lua
rb.isValid
```

Returns whether the rigidbody is valid.

#### Returns
```lua
boolean
```

---

### `isStatic`

```lua
rb.isStatic
```

Defines whether the rigidbody is static (immovable).

#### Returns
```lua
boolean
```

#### Example
```lua
rb.isStatic = true
```

---

### `mass`

```lua
rb.mass
```

Mass of the rigidbody.

#### Returns
```lua
number
```

#### Example
```lua
rb.mass = 10.0
```

---

### `gravityScale`

```lua
rb.gravityScale
```

Multiplier for gravity affecting this body.

#### Returns
```lua
number
```

---

### `friction`

```lua
rb.friction
```

Surface friction coefficient.

#### Returns
```lua
number
```

---

### `velocity`

```lua
rb.velocity
```

Current linear velocity.

#### Returns
```lua
Vector3
```

#### Example
```lua
rb.velocity = Vector3(0, 10, 0)
```

---

## Methods

### `addVelocity`

```lua
rb:addVelocity(velocity)
```

Adds velocity to the current rigidbody motion.

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| velocity | Vector3 | Velocity to add |

#### Returns
```lua
nil
```

#### Example
```lua
rb:addVelocity(Vector3(1, 0, 0))
```

---

## Example Usage

```lua
local rb = entity.rigidbody

rb.mass = 5
rb.gravityScale = 1

rb.velocity = Vector3(0, 5, 0)
rb:addVelocity(Vector3(1, 0, 0))
```