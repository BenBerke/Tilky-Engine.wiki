# UISprite

The `UISprite` component controls textured UI rendering for interface elements.

---

## Properties

### `isValid`

```lua
uiSprite.isValid
```

Returns whether the UISprite component is valid.

#### Returns
```lua
boolean
```

---

### `textureIndex`

```lua
uiSprite.textureIndex
```

Gets or sets the texture used by the UI sprite.

#### Type
```lua
number
```

#### Example
```lua
uiSprite.textureIndex = 3
```

---

## Example Usage

```lua
local sprite = entity.uiSprite

sprite.textureIndex = 1
```