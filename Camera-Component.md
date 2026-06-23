# Camera

The `Camera` component controls view orientation, projection settings, and camera direction.

---

## Properties

### `isValid`

```lua
camera.isValid
```

Returns whether the camera component is valid.

#### Returns
```lua
boolean
```

---

### `isActive`

```lua
camera.isActive
```

Enables or disables this camera.

#### Returns
```lua
boolean
```

#### Example
```lua
camera.isActive = true
```

---

### `yaw`

```lua
camera.yaw
```

Horizontal rotation of the camera.

#### Returns
```lua
number
```

#### Example
```lua
camera.yaw = camera.yaw + 1.0
```

---

### `pitch`

```lua
camera.pitch
```

Vertical rotation of the camera.

#### Returns
```lua
number
```

#### Example
```lua
camera.pitch = math.clamp(camera.pitch, -89, 89)
```

---

### `fov`

```lua
camera.fov
```

Field of view in degrees.

#### Returns
```lua
number
```

---

### `aspectRatio`

```lua
camera.aspectRatio
```

Screen aspect ratio.

#### Returns
```lua
number
```

---

### `nearPlane`

```lua
camera.nearPlane
```

Near clipping plane distance.

#### Returns
```lua
number
```

---

### `farPlane`

```lua
camera.farPlane
```

Far clipping plane distance.

#### Returns
```lua
number
```

---

### `forward`

```lua
camera.forward
```

Forward direction vector of the camera.

#### Returns
```lua
Vector3
```

---

### `target`

```lua
camera.target
```

The target point the camera is looking at.

#### Returns
```lua
Vector3
```

---

## Example

```lua
local cam = entity.camera

cam.yaw = cam.yaw + Input.GetMousePosition().x * 0.1
cam.pitch = math.clamp(cam.pitch, -80, 80)

cam.fov = 75
```