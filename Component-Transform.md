# Transform

The `Transform` component defines an entity’s position, scale, orientation, and spatial state in world space.

---

## Properties

### `isValid`

```lua
t.isValid
```

Returns whether the transform is valid.

#### Returns
```lua
boolean
```

---

### `position`

```lua
t.position
```

World position of the entity.

_**[WARNING]:**_ y and z fields are swapped. So t.position.z = World Y, t.position.y = World Z

#### Type
```lua
Vector3
```

#### Example
```lua
t.position = Vector3(10, 0, 5)
```

---

### `scale`

```lua
t.scale
```

Local scale of the entity.

_**[WARNING]:**_ y and z fields are swapped. So t.scale.z = World Y, t.scale.y = World Z

#### Type
```lua
Vector3
```

---

### `relativeHeight`

```lua
t.relativeHeight
```

Height offset relative to the sector/floor system.

#### Type
```lua
number
```

---

### `forward`

```lua
t.forward
```

Forward direction vector.

#### Type
```lua
Vector3
```

---

### `sectorIndex`

```lua
t.sectorIndex
```

Index of the sector the entity belongs to.

#### Type
```lua
number
```

---

### `isDirty`

```lua
t.isDirty
```

Marks whether the transform needs recalculation.

#### Type
```lua
boolean
```

---

## Methods

### `addPosition`

```lua
t:addPosition(offset)
```

Adds a positional offset to the current transform.

---

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| offset | Vector3 | Movement offset |

---

#### Returns
```lua
nil
```

---

#### Example

```lua
t:addPosition(Vector3(1, 0, 0))
```

---

## Example Usage

```lua
local t = entity.transform

t.position = Vector3(0, 5, 0)
t:addPosition(Vector3(1, 0, 0))
```