# GameTime

The `GameTime` global provides timing information for frame-rate-independent gameplay and movement.

---

## Properties

### `deltaTime`

```lua
GameTime.deltaTime
```

The time elapsed since the previous frame. Use it to make movement and other time-based behavior independent of the frame rate.

This property is read-only.

#### Returns

```lua
number
```

#### Example

```lua
local movementSpeed = 5.0

Owner.transform.position.x =
    Owner.transform.position.x + movementSpeed * GameTime.deltaTime
```

---

## Example Usage

```lua
local movementSpeed = 5.0

function Update()
    if Input.GetKey("W") then
        Owner.transform.position.z = Owner.transform.position.z + movementSpeed * GameTime.deltaTime
    end

    if Input.GetKey("S") then
        Owner.transform.position.z = Owner.transform.position.z - movementSpeed * GameTime.deltaTime
    end
end
```
