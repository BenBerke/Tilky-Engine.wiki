# UIText

The `UIText` component controls on-screen text rendering for UI elements.

---

## Properties

### `isValid`

```lua
uiText.isValid
```

Returns whether the UIText component is valid.

#### Returns
```lua
boolean
```

---

### `text`

```lua
uiText.text
```

Gets or sets the displayed string content.

#### Type
```lua
string
```

#### Example
```lua
uiText.text = "Hello World"
```

---

## Example Usage

```lua
local text = entity.uiText

text.text = "Score: 100"
```