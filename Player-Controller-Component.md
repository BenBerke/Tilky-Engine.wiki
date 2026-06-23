# PlayerController

The `PlayerController` component handles first-person movement, input response, and player physics behavior.

---

## Properties

### `isValid`

```lua
pc.isValid
```

Returns whether the component is valid.

#### Returns
```lua
boolean
```

---

### `isActive`

```lua
pc.isActive
```

Enables or disables player control.

#### Returns
```lua
boolean
```

#### Example
```lua
pc.isActive = true
```

---

### `speed`

```lua
pc.speed
```

Walking movement speed.

#### Returns
```lua
number
```

---

### `runningSpeed`

```lua
pc.runningSpeed
```

Sprint movement speed.

#### Returns
```lua
number
```

---

### `jumpPower`

```lua
pc.jumpPower
```

Jump force applied when jumping.

#### Returns
```lua
number
```

---

### `eyeHeight`

```lua
pc.eyeHeight
```

Camera height relative to player position.

#### Returns
```lua
number
```

---

### `friction`

```lua
pc.friction
```

Movement friction / damping factor.

#### Returns
```lua
number
```

---

### `sensitivityX`

```lua
pc.sensitivityX
```

Mouse sensitivity on X axis.

#### Returns
```lua
number
```

---

### `sensitivityY`

```lua
pc.sensitivityY
```

Mouse sensitivity on Y axis.

#### Returns
```lua
number
```

---

### `noClip`

```lua
pc.noClip
```

Disables collision for free movement.

#### Returns
```lua
boolean
```

---

### Read-only Properties

### `velocity`

```lua
pc.velocity
```

Current movement velocity.

#### Returns
```lua
Vector3
```

---

### `currentSpeed`

```lua
pc.currentSpeed
```

Current computed movement speed.

#### Returns
```lua
number
```

---

### `currentEyeHeight`

```lua
pc.currentEyeHeight
```

Current smoothed camera height.

#### Returns
```lua
number
```

---

## Example Usage

```lua
local pc = entity.playerController

pc.speed = 5
pc.runningSpeed = 9
pc.jumpPower = 6

if Input.GetKey("W") then
    print(pc.currentSpeed)
end
```