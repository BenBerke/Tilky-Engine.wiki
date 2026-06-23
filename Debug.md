# Debug

The `Debug` table provides logging and editor output utilities for Lua scripts. These functions are mainly used for debugging gameplay logic and printing runtime information.

---

## Functions

### `Print`

```lua
Debug.Print(...)
```

Prints a formatted message to the engine/editor console.

---

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| ... | any | Variadic arguments (converted to string) |

---

#### Returns

```lua
nil
```

---

#### Example

```lua
Debug.Print("Player position:", entity.transform.position)
```

---

## Logging Functions

All logging functions accept **variadic arguments** and internally convert them into a single string.

---

### `LogInfo`

```lua
Debug.LogInfo(...)
```

Logs an informational message.

#### Example

```lua
Debug.LogInfo("Game started", true)
```

---

### `LogWarning`

```lua
Debug.LogWarning(...)
```

Logs a warning message.

#### Example

```lua
Debug.LogWarning("Low health:", hp)
```

---

### `LogError`

```lua
Debug.LogError(...)
```

Logs an error message.

#### Example

```lua
Debug.LogError("Failed to load level:", levelName)
```

---

### `LogCritical`

```lua
Debug.LogCritical(...)
```

Logs a critical error message.

#### Example

```lua
Debug.LogCritical("Renderer crashed!")
```

---

## Notes

- All arguments are converted using a safe string serializer.
- Unsupported types are represented as:
```text
<object>
```
- Output goes through `spdlog` and engine editor console which is inside Logs/ (if you are on Windows that is C:\Users\x\Documents\Tilky Engine\Logs\engine_logt.txt)
- These functions are intended for debugging only, not gameplay logic.