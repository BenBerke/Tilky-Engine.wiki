# Lua Input Bindings

The `Input` table exposes keyboard and mouse input handling to Lua scripts. Keys are referenced using string names (e.g. `"W"`, `"Space"`, `"Left"`), which are internally mapped to SDL scancodes.

---

## Key Input

### `GetKeyDown`

```lua
local pressed = Input.GetKeyDown(key)
```

Returns `true` on the frame the key is first pressed.

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| key | string | Key name (e.g. `"A"`, `"Space"`) |

#### Returns

```lua
boolean
```

`true` if the key was just pressed this frame.

---

### `GetKey`

```lua
local held = Input.GetKey(key)
```

Returns `true` while the key is being held down.

#### Parameters

| Name | Type |
|------|------|
| key | string |

#### Returns

```lua
boolean
```

`true` if the key is currently held.

---

### `GetKeyUp`

```lua
local released = Input.GetKeyUp(key)
```

Returns `true` on the frame the key is released.

#### Parameters

| Name | Type |
|------|------|
| key | string |

#### Returns

```lua
boolean
```

`true` if the key was released this frame.

---

## Multi-Key Input

### `GetDoubleKeyDown`

```lua
local pressed = Input.GetDoubleKeyDown(keyA, keyB)
```

Returns `true` when a specific key combination is first pressed.

#### Parameters

| Name | Type |
|------|------|
| keyA | string |
| keyB | string |

#### Returns

```lua
boolean
```

`true` if both keys are triggered as a combined input.

---

### `GetDoubleKey`

```lua
local held = Input.GetDoubleKey(keyA, keyB)
```

Returns `true` while both keys are held.

#### Parameters

| Name | Type |
|------|------|
| keyA | string |
| keyB | string |

#### Returns

```lua
boolean
```

`true` if both keys are currently held.

---

## Mouse Input

### `GetMouseButtonDown`

```lua
local pressed = Input.GetMouseButtonDown(button)
```

Triggered when a mouse button is first pressed.

#### Parameters

| Name | Type |
|------|------|
| button | number |

#### Returns

```lua
boolean
```

---

### `GetMouseButton`

```lua
local held = Input.GetMouseButton(button)
```

Returns `true` while the mouse button is held.

#### Parameters

| Name | Type |
|------|------|
| button | number |

#### Returns

```lua
boolean
```

---

### `GetMouseButtonUp`

```lua
local released = Input.GetMouseButtonUp(button)
```

Triggered when a mouse button is released.

#### Parameters

| Name | Type |
|------|------|
| button | number |

#### Returns

```lua
boolean
```

---

### `GetMousePosition`

```lua
local pos = Input.GetMousePosition()
```

Returns the current mouse position.

#### Returns

```lua
Vector2
```

---

## Key Names

Keys are passed as strings:

### Letters
```
"A" "B" "C" ... "Z"
```

### Numbers
```
"0" "1" "2" ... "9"
```

### Common Keys
```
"Space"
"Enter"
"Escape"
"Tab"
"Backspace"
```

### Arrow Keys
```
"Left"
"Right"
"Up"
"Down"
```

### Modifiers
```
"LShift" "RShift"
"LCtrl"  "RCtrl"
"LAlt"   "RAlt"
```

---

## Mouse Buttons

```lua
Input.MouseLeft
Input.MouseMiddle
Input.MouseRight
```

---

## Example

```lua
if Input.GetKeyDown("W") then
    print("Move forward")
end

if Input.GetMouseButton(Input.MouseLeft) then
    print("Shooting")
end

local mousePos = Input.GetMousePosition()
```