# Decal

The `Decal` component allows placement of textures on walls with precise positional and geometric control.

---

## Properties

### `wallIndex`

```lua
decal.wallIndex
```

Index of the wall the decal is attached to.

#### Type
```lua
number
```

---

### `verticalPos`

```lua
decal.verticalPos
```

Vertical placement offset on the wall.

#### Type
```lua
number
```

---

### `horizontalPos`

```lua
decal.horizontalPos
```

Horizontal placement offset on the wall.

#### Type
```lua
number
```

---

### `wallNormalOffset`

```lua
decal.wallNormalOffset
```

Offset along the wall normal direction.

#### Type
```lua
number
```

---

### `wallT`

```lua
decal.wallT
```

Interpolation value along the wall segment (0–1 range).

#### Type
```lua
number
```

---

### `baseHeight`

```lua
decal.baseHeight
```

Base height of the decal in world space.

#### Type
```lua
number
```

---

### `absHeight`

```lua
decal.absHeight
```

Absolute computed height of the decal.

#### Type
```lua
number
```

---

## Example Usage

```lua
local decal = entity.decal

decal.wallIndex = 5
decal.wallT = 0.5
decal.verticalPos = 1.2
```