# Game Bindings

The `Game` table exposes high-level engine and editor functionality to Lua scripts.

---

## Functions

### `LoadLevel`

```lua
Game.LoadLevel(levelName)
```

Loads a level/scene by name.

---

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| levelName | string | Name of the level to load |

---

#### Returns

```lua
nil
```

---

#### Example

```lua
Game.LoadLevel("TestMap")
```

---

## Notes

- This function immediately triggers a level change through the editor/runtime system.
- Any unsaved runtime state may be lost depending on engine configuration.