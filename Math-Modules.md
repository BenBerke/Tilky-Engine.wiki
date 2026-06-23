# Lua Scripting Math Functions

The `Tmath` table provides utility functions for common mathematical operations, vector calculations, interpolation, angle conversion, and random number generation.

---

## Namespace

```lua
Tmath
```

---

## Angle Conversion

### `DegToRad`

```lua
local radians = Tmath.DegToRad(degrees)
```

Converts an angle from degrees to radians.

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| degrees | number | Angle in degrees |

#### Returns

```lua
number
```

Angle in radians.

#### Example

```lua
local angle = Tmath.DegToRad(90)
```

---

### `RadToDeg`

```lua
local degrees = Tmath.RadToDeg(radians)
```

Converts an angle from radians to degrees.

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| radians | number | Angle in radians |

#### Returns

```lua
number
```

Angle in degrees.

#### Example

```lua
local angle = Tmath.RadToDeg(3.14159)
```

---

## Utility Functions

### `Clamp`

```lua
local value = Tmath.Clamp(value, minValue, maxValue)
```

Restricts a value to a specified range.

#### Parameters

| Name | Type |
|------|------|
| value | number |
| minValue | number |
| maxValue | number |

#### Returns

```lua
number
```

The clamped value.

#### Example

```lua
local health = Tmath.Clamp(playerHealth, 0, 100)
```

---

### `Lerp`

```lua
local value = Tmath.Lerp(a, b, t)
```

Linearly interpolates between two values.

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| a | number | Start value |
| b | number | End value |
| t | number | Interpolation factor |

#### Returns

```lua
number
```

Interpolated value.

#### Example

```lua
local alpha = Tmath.Lerp(0, 100, 0.5)
-- Returns 50
```

---

## Vector2 Functions

### `Vector2Distance`

```lua
local distance = Tmath.Vector2Distance(a, b)
```

Returns the distance between two `Vector2` values.

#### Parameters

| Name | Type |
|------|------|
| a | Vector2 |
| b | Vector2 |

#### Returns

```lua
number
```

Distance between the vectors.

---

### `Vector2DistanceSquared`

```lua
local distance = Tmath.Vector2DistanceSquared(a, b)
```

Returns the squared distance between two vectors.

This is faster than `Vector2Distance()` because it avoids a square root operation.

#### Parameters

| Name | Type |
|------|------|
| a | Vector2 |
| b | Vector2 |

#### Returns

```lua
number
```

Squared distance.

---

### `Vector2Dot`

```lua
local dot = Tmath.Vector2Dot(a, b)
```

Returns the dot product of two vectors.

#### Parameters

| Name | Type |
|------|------|
| a | Vector2 |
| b | Vector2 |

#### Returns

```lua
number
```

Dot product result.

---

## Vector3 Functions

### `Vector3Distance`

```lua
local distance = Tmath.Vector3Distance(a, b)
```

Returns the distance between two `Vector3` values.

#### Parameters

| Name | Type |
|------|------|
| a | Vector3 |
| b | Vector3 |

#### Returns

```lua
number
```

Distance between the vectors.

---

### `Vector3DistanceSquared`

```lua
local distance = Tmath.Vector3DistanceSquared(a, b)
```

Returns the squared distance between two vectors.

This is faster than `Vector3Distance()` because it avoids a square root operation.

#### Parameters

| Name | Type |
|------|------|
| a | Vector3 |
| b | Vector3 |

#### Returns

```lua
number
```

Squared distance.

---

### `Vector3Dot`

```lua
local dot = Tmath.Vector3Dot(a, b)
```

Returns the dot product of two vectors.

#### Parameters

| Name | Type |
|------|------|
| a | Vector3 |
| b | Vector3 |

#### Returns

```lua
number
```

Dot product result.

---

### `Vector3Cross`

```lua
local cross = Tmath.Vector3Cross(a, b)
```

Calculates the cross product of two vectors.

#### Parameters

| Name | Type |
|------|------|
| a | Vector3 |
| b | Vector3 |

#### Returns

```lua
Vector3
```

The resulting perpendicular vector.

#### Example

```lua
local right = Tmath.Vector3Cross(forward, up)
```

---

## Random Numbers

### `Random`

Generates random integer values.

#### Overloads

##### Maximum Value

```lua
local value = Tmath.Random(max)
```

Returns a random integer in the range:

```text
0 to max - 1
```

###### Parameters

| Name | Type |
|------|------|
| max | number |

###### Returns

```lua
number
```

A random integer between `0` and `max - 1`.

---

##### Minimum and Maximum

```lua
local value = Tmath.Random(min, max)
```

Returns a random integer in the range:

```text
min to max
```

###### Parameters

| Name | Type |
|------|------|
| min | number |
| max | number |

###### Returns

```lua
number
```

A random integer between `min` and `max` (inclusive).

#### Examples

```lua
local dice = Tmath.Random(1, 6)

local enemyIndex = Tmath.Random(10)
```

---

### `RandomF`

Generates random floating-point values.

#### Overloads

##### No Parameters

```lua
local value = Tmath.RandomF()
```

Returns a random float in the range:

```text
0.0 to 1.0
```

###### Returns

```lua
number
```

A random floating-point value between `0.0` and `1.0`.

---

##### Maximum Value

```lua
local value = Tmath.RandomF(max)
```

Returns a random float in the range:

```text
0.0 to max
```

###### Parameters

| Name | Type |
|------|------|
| max | number |

###### Returns

```lua
number
```

A random floating-point value between `0.0` and `max`.

---

##### Minimum and Maximum

```lua
local value = Tmath.RandomF(min, max)
```

Returns a random float in the range:

```text
min to max
```

###### Parameters

| Name | Type |
|------|------|
| min | number |
| max | number |

###### Returns

```lua
number
```

A random floating-point value between `min` and `max`.

#### Examples

```lua
local chance = Tmath.RandomF()

local speed = Tmath.RandomF(0.5, 2.0)

local spread = Tmath.RandomF(5.0)
```