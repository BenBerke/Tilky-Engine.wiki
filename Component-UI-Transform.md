# UITransform

The `UITransform` component controls layout, positioning, scaling, and rotation of UI elements in screen space.

---

## Properties

### `isValid`

```lua
ui.isValid
```

Returns whether the UITransform component is valid.

#### Returns
```lua
boolean
```

---

### `anchorMin`

```lua
ui.anchorMin
```

Minimum anchor point of the UI element.

#### Type
```lua
Vector2
```

#### Example
```lua
ui.anchorMin = Vector2(0, 0)
```

---

### `anchorMax`

```lua
ui.anchorMax
```

Maximum anchor point of the UI element.

#### Type
```lua
Vector2
```

---

### `pivot`

```lua
ui.pivot
```

Pivot point used for rotation and scaling.

#### Type
```lua
Vector2
```

---

### `position`

```lua
ui.position
```

Local UI position.

#### Type
```lua
Vector2
```

---

### `scale`

```lua
ui.scale
```

UI scale factor.

#### Type
```lua
Vector2
```

---

### `rotation`

```lua
ui.rotation
```

Rotation in degrees.

#### Type
```lua
number
```

---

## Read-only Properties

### `resolvedPosition`

```lua
ui.resolvedPosition
```

Final computed screen position after layout calculations.

#### Returns
```lua
Vector2
```

---

### `resolvedSize`

```lua
ui.resolvedSize
```

Final computed size after layout calculations.

#### Returns
```lua
Vector2
```

---

## Example Usage

```lua
local ui = entity.uiTransform

ui.anchorMin = Vector2(0, 0)
ui.anchorMax = Vector2(1, 1)
ui.position = Vector2(100, 200)
```