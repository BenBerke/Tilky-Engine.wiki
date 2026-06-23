# AudioSource

The `AudioSource` component controls 3D spatial audio playback and sound properties.

---

## Properties

### `isValid`

```lua
audio.isValid
```

Returns whether the component is still valid.

#### Returns
```lua
boolean
```

---

### `name`

```lua
audio.name
```

Returns the internal name of the audio source.

#### Returns
```lua
string
```

---

### `soundIndex`

```lua
audio.soundIndex
```

Gets or sets the currently assigned sound.

#### Returns
```lua
number
```

#### Example
```lua
audio.soundIndex = 2
```

---

### `pitch`

```lua
audio.pitch
```

Controls playback pitch.

#### Returns
```lua
number
```

#### Example
```lua
audio.pitch = 1.2
```

---

### `gain`

```lua
audio.gain
```

Controls volume (gain).

#### Returns
```lua
number
```

#### Example
```lua
audio.gain = 0.5
```

---

### `looping`

```lua
audio.looping
```

Enables or disables looping playback.

#### Returns
```lua
boolean
```

---

### `playOnStart`

```lua
audio.playOnStart
```

If `true`, sound plays automatically when the scene starts.

#### Returns
```lua
boolean
```

---

### `referenceDistance`

```lua
audio.referenceDistance
```

Distance at which the sound starts attenuating.

#### Returns
```lua
number
```

---

### `maxDistance`

```lua
audio.maxDistance
```

Maximum distance the sound can be heard.

#### Returns
```lua
number
```

---

### `rollOffFactor`

```lua
audio.rollOffFactor
```

Controls how quickly sound attenuates with distance.

#### Returns
```lua
number
```

---

### `innerConeAngle`

```lua
audio.innerConeAngle
```

Inner angle of directional sound cone.

#### Returns
```lua
number
```

---

### `outerConeAngle`

```lua
audio.outerConeAngle
```

Outer angle of directional sound cone.

#### Returns
```lua
number
```

---

### `outerGain`

```lua
audio.outerGain
```

Volume outside the outer cone.

#### Returns
```lua
number
```

---

## Methods

### `play`

```lua
audio:play()
```

Plays the assigned sound.

#### Returns
```lua
nil
```

---

### `setSourcePosition`

```lua
audio:setSourcePosition(position)
```

Sets the world position of the audio source.

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| position | Vector3 | World position of sound source |

#### Returns
```lua
nil
```

---

## Example

```lua
local audio = entity.audioSource

audio.gain = 0.8
audio.pitch = 1.1
audio.looping = true

audio:play()
```