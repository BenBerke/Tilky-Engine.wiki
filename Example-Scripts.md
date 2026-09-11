## Keyboard Movement

``` lua
---@field targetTransform Transform @ Target Transform
targetTransform = nil

---@field movementSpeed number @ Movement Speed
movementSpeed = 5.0

---@field normalizeDiagonal boolean @ Normalize Diagonal Movement
normalizeDiagonal = true

---@field forwardKey string @ Forward Key
forwardKey = "W"

---@field backwardKey string @ Backward Key
backwardKey = "S"

---@field leftKey string @ Left Key
leftKey = "A"

---@field rightKey string @ Right Key
rightKey = "D"

local warnedAboutReference = false

local function HasTransform()
    if targetTransform ~= nil and targetTransform.isValid then
        return true
    end

    if not warnedAboutReference then
        Debug.LogWarning("KeyboardMover needs a Transform reference")
        warnedAboutReference = true
    end

    return false
end

function Update()
    if not HasTransform() then
        return
    end

    local x = 0.0
    local z = 0.0

    if Input.GetKey(leftKey) then x = x - 1.0 end
    if Input.GetKey(rightKey) then x = x + 1.0 end
    if Input.GetKey(forwardKey) then z = z + 1.0 end
    if Input.GetKey(backwardKey) then z = z - 1.0 end

    if x == 0.0 and z == 0.0 then
        return
    end

    if normalizeDiagonal then
        local length = math.sqrt(x * x + z * z)
        x = x / length
        z = z / length
    end

    local distance = movementSpeed * GameTime.deltaTime
    targetTransform:addPosition(Vector3(x * distance, 0.0, z * distance))
end
```

## Open Door on Ray Hit

```lua
---@field rayOrigin Transform @ Ray Origin
rayOrigin = nil

---@field rayCamera Camera @ Ray Camera
rayCamera = nil

---@field targetSectorID integer @ Target Sector ID
targetSectorID = 0

---@field floorIndex integer @ Floor Index
floorIndex = 1

---@field activationKey string @ Activation Key
activationKey = "E"

---@field rayLength number @ Ray Length
rayLength = 100.0

---@field movementSpeed number @ Floor Movement Speed
movementSpeed = 8.0

---@field holdAtCeiling number @ Hold At Ceiling
holdAtCeiling = 0.25

---@field ignoredEntityID integer @ Ignored Entity ID
ignoredEntityID = 0

local STATE_IDLE = 0
local STATE_RAISING = 1
local STATE_WAITING = 2
local STATE_LOWERING = 3

local state = STATE_IDLE
local activeFloor = nil
local originalFloorHeight = 0.0
local targetCeilingHeight = 0.0
local waitRemaining = 0.0

local function MoveTowards(current, target, maxDelta)
    if current < target then
        return math.min(current + maxDelta, target)
    end

    return math.max(current - maxDelta, target)
end

local function FinishAnimation()
    state = STATE_IDLE
    activeFloor = nil
    waitRemaining = 0.0
end

local function RestoreFloor()
    if activeFloor ~= nil and activeFloor.isValid then
        activeFloor.floorHeight = originalFloorHeight
    end

    FinishAnimation()
end

local function BeginAnimationFromRay()
    if state ~= STATE_IDLE then
        return
    end

    if rayOrigin == nil or not rayOrigin.isValid then
        Debug.LogWarning("RaiseSectorFloorOnRay needs a Transform ray origin")
        return
    end

    if rayCamera == nil or not rayCamera.isValid then
        Debug.LogWarning("RaiseSectorFloorOnRay needs a Camera reference")
        return
    end

    if movementSpeed <= 0.0 then
        Debug.LogWarning("Floor movement speed must be greater than zero")
        return
    end

    local direction = rayCamera.forward

    if direction.lengthSquared <= 0.0 then
        Debug.LogWarning("Cannot cast a ray with a zero direction")
        return
    end

    local hit = Game.Raycast(
        rayOrigin.position,
        direction.normalized,
        math.max(0.0, rayLength),
        ignoredEntityID,
        true
    )

    if hit == nil or hit.type ~= "Wall" then
        return
    end

    local wall = hit.wall

    if wall == nil or not wall.isValid then
        return
    end

    local belongsToTargetSector =
        wall.frontSector == targetSectorID or
        wall.backSector == targetSectorID

    if not belongsToTargetSector then
        return
    end

    -- WallRef exposes only sector IDs. The actual SectorRef must therefore
    -- come from the raycast result.
    local sector = hit.sector

    if sector == nil or not sector.isValid or sector.id ~= targetSectorID then
        Debug.LogWarning(
            "The wall belongs to sector", targetSectorID,
            "but the raycast did not return that SectorRef"
        )
        return
    end

    if floorIndex < 1 or floorIndex > sector.floorCount then
        Debug.LogWarning(
            "Invalid floor index", floorIndex,
            "for sector", targetSectorID
        )
        return
    end

    local floor = sector:GetFloor(floorIndex)

    if floor == nil or not floor.isValid then
        Debug.LogWarning("Could not get the requested sector floor")
        return
    end

    if floor.ceilingHeight <= floor.floorHeight then
        Debug.LogWarning("The sector ceiling must be above its floor")
        return
    end

    activeFloor = floor
    originalFloorHeight = floor.floorHeight
    targetCeilingHeight = floor.ceilingHeight
    waitRemaining = math.max(0.0, holdAtCeiling)
    state = STATE_RAISING
end

function Update()
    if Input.GetKeyDown(activationKey) then
        BeginAnimationFromRay()
    end

    if state == STATE_IDLE then
        return
    end

    if activeFloor == nil or not activeFloor.isValid then
        FinishAnimation()
        return
    end

    local maxDelta = movementSpeed * GameTime.deltaTime

    if state == STATE_RAISING then
        activeFloor.floorHeight = MoveTowards(
            activeFloor.floorHeight,
            targetCeilingHeight,
            maxDelta
        )

        if activeFloor.floorHeight >= targetCeilingHeight then
            activeFloor.floorHeight = targetCeilingHeight

            if waitRemaining > 0.0 then
                state = STATE_WAITING
            else
                state = STATE_LOWERING
            end
        end

    elseif state == STATE_WAITING then
        waitRemaining = waitRemaining - GameTime.deltaTime

        if waitRemaining <= 0.0 then
            state = STATE_LOWERING
        end

    elseif state == STATE_LOWERING then
        activeFloor.floorHeight = MoveTowards(
            activeFloor.floorHeight,
            originalFloorHeight,
            maxDelta
        )

        if activeFloor.floorHeight <= originalFloorHeight then
            activeFloor.floorHeight = originalFloorHeight
            FinishAnimation()
        end
    end
end

function OnDisable()
    RestoreFloor()
end

function OnDestroy()
    RestoreFloor()
end
```

## Sprite Color Toggle
``` lua
---@field targetSprite Sprite @ Target Sprite
targetSprite = nil

---@field normalColor Vector4 @ Normal Color
normalColor = Vector4(1.0, 1.0, 1.0, 1.0)

---@field highlightedColor Vector4 @ Highlighted Color
highlightedColor = Vector4(1.0, 0.25, 0.1, 1.0)

---@field toggleKey string @ Toggle Key
toggleKey = "E"

---@field startHighlighted boolean @ Start Highlighted
startHighlighted = false

local highlighted = false

local function ApplyColor()
    if targetSprite == nil or not targetSprite.isValid then
        return
    end

    if highlighted then
        targetSprite.color = highlightedColor
    else
        targetSprite.color = normalColor
    end
end

function Start()
    highlighted = startHighlighted
    ApplyColor()
end

function Update()
    if Input.GetKeyDown(toggleKey) then
        highlighted = not highlighted
        ApplyColor()
    end
end
```

## Play Audio On Key

```lua
---@field audio AudioSource @ Audio Source
audio = nil

---@field soundAsset Asset @ Sound Asset
soundAsset = nil

---@field playKey string @ Play Key
playKey = "E"

---@field volume number @ Gain
volume = 1.0

---@field pitch number @ Pitch
pitch = 1.0

---@field loopSound boolean @ Loop
loopSound = false

---@field playWhenStarted boolean @ Play When Started
playWhenStarted = false

local warnedAboutReference = false

local function HasAudio()
    if audio ~= nil and audio.isValid then
        return true
    end

    if not warnedAboutReference then
        Debug.LogWarning("AudioOnKey needs an AudioSource reference")
        warnedAboutReference = true
    end

    return false
end

function Start()
    if not HasAudio() then
        return
    end

    if soundAsset ~= nil and soundAsset ~= "" then
        audio.soundFileName = soundAsset
    end

    audio.gain = volume
    audio.pitch = pitch
    audio.looping = loopSound

    if playWhenStarted then
        audio:play()
    end
end

function Update()
    if HasAudio() and Input.GetKeyDown(playKey) then
        audio:play()
    end
end
```

## Camera Zoom

``` lua
---@field targetCamera Camera @ Target Camera
targetCamera = nil

---@field normalFov number @ Normal FOV
normalFov = 75.0

---@field zoomFov number @ Zoom FOV
zoomFov = 35.0

---@field responseSpeed number @ Response Speed
responseSpeed = 14.0

---@field zoomKey string @ Zoom Key
zoomKey = "Z"

function Start()
    if targetCamera ~= nil and targetCamera.isValid then
        targetCamera.fov = normalFov
    end
end

function Update()
    if targetCamera == nil or not targetCamera.isValid then
        return
    end

    local targetFov = normalFov
    if Input.GetKey(zoomKey) then
        targetFov = zoomFov
    end

    if responseSpeed <= 0.0 then
        targetCamera.fov = targetFov
        return
    end

    local blend = 1.0 - math.exp(-responseSpeed * GameTime.deltaTime)
    targetCamera.fov = targetCamera.fov + (targetFov - targetCamera.fov) * blend
end
```

## Load Level on Key

``` lua
---@field levelName string @ Level Name
levelName = "Level2"

---@field loadKey string @ Load Key
loadKey = "Enter"

function Update()
    if Input.GetKeyDown(loadKey) then
        if levelName == "" then
            Debug.LogWarning("LoadLevelOnKey has no level name")
            return
        end

        Debug.Print("Loading level", levelName)
        Game.LoadLevel(levelName)
    end
end
```

## Jumping

``` lua
---@field body Rigidbody @ Rigidbody
body = nil

---@field jumpVelocity number @ Jump Velocity
jumpVelocity = 8.0

---@field jumpKey string @ Jump Key
jumpKey = "Space"

---@field requireGrounded boolean @ Require Grounded
requireGrounded = true

local jumpQueued = false

function Update()
    if Input.GetKeyDown(jumpKey) then
        jumpQueued = true
    end
end

function FixedUpdate()
    if not jumpQueued then
        return
    end

    jumpQueued = false

    if body == nil or not body.isValid then
        Debug.LogWarning("RigidbodyJump needs a Rigidbody reference")
        return
    end

    if requireGrounded and not body.isGrounded then
        return
    end

    local velocity = body.velocity
    velocity.y = jumpVelocity
    body.velocity = velocity
end
```

## Health

```lua
---@field maxHealth integer @ Maximum Health
maxHealth = 100

---@field startingHealth integer @ Starting Health
startingHealth = 100

---@field destroyOnDeath boolean @ Destroy On Death
destroyOnDeath = true

local currentHealth = 0
local dead = false

function Start()
    maxHealth = math.max(1, maxHealth)
    currentHealth = math.min(maxHealth, math.max(0, startingHealth))
    dead = currentHealth <= 0

    Debug.Print("Health started:", currentHealth, "/", maxHealth)
end

function GetHealth()
    return currentHealth
end

function GetHealthFraction()
    return currentHealth / maxHealth
end

function IsDead()
    return dead
end

function TakeDamage(amount)
    if dead or type(amount) ~= "number" or amount <= 0 then
        return
    end

    currentHealth = math.max(0, currentHealth - amount)
    Debug.Print("Damage:", amount, "Health:", currentHealth, "/", maxHealth)

    if currentHealth > 0 then
        return
    end

    dead = true
    Debug.Print("GameObject died")

    if destroyOnDeath then
        gameObject:Destroy()
    end
end

function Heal(amount)
    if dead or type(amount) ~= "number" or amount <= 0 then
        return
    end

    currentHealth = math.min(maxHealth, currentHealth + amount)
end

function OnDestroy()
    Debug.Print("Health behaviour destroyed")
end
```

## Damage On Key

``` lua
---@field targetHealth Behaviour @ Target Health Behaviour
targetHealth = nil

---@field feedbackAudio AudioSource @ Feedback Audio
feedbackAudio = nil

---@field damage integer @ Damage
damage = 25

---@field attackKey string @ Attack Key
attackKey = "F"

---@field cooldown number @ Cooldown
cooldown = 0.25

local cooldownRemaining = 0.0

function Update()
    cooldownRemaining = math.max(0.0, cooldownRemaining - GameTime.deltaTime)

    if cooldownRemaining > 0.0 or not Input.GetKeyDown(attackKey) then
        return
    end

    if targetHealth == nil or not targetHealth.isValid then
        Debug.LogWarning("DamageOnKey needs a valid Health Behaviour reference")
        return
    end

    targetHealth:TakeDamage(damage)
    cooldownRemaining = math.max(0.0, cooldown)

    if feedbackAudio ~= nil and feedbackAudio.isValid then
        feedbackAudio:play()
    end
end
```

## Hitscan Weapon

```lua
---@field rayOrigin Transform @ Ray Origin
rayOrigin = nil

---@field aimCamera Camera @ Aim Camera
aimCamera = nil

---@field shotAudio AudioSource @ Shot Audio
shotAudio = nil

---@field range number @ Range
range = 100.0

---@field secondsBetweenShots number @ Seconds Between Shots
secondsBetweenShots = 0.15

---@field automatic boolean @ Automatic Fire
automatic = true

---@field requireCollider boolean @ Require Entity Collider
requireCollider = true

---@field ignoredEntityID integer @ Ignored Entity ID
ignoredEntityID = 0

---@field startingAmmo integer @ Starting Ammo (-1 Is Infinite)
startingAmmo = 30

---@field logMisses boolean @ Log Misses
logMisses = false

local ammo = 0
local cooldownRemaining = 0.0

local function WantsToFire()
    if automatic then
        return Input.GetMouseButton(Input.MouseLeft)
    end

    return Input.GetMouseButtonDown(Input.MouseLeft)
end

local function CanFire()
    if cooldownRemaining > 0.0 then
        return false
    end

    return ammo ~= 0
end

function GetAmmo()
    return ammo
end

function Reload(amount)
    if type(amount) ~= "number" or amount <= 0 or ammo < 0 then
        return
    end

    ammo = ammo + amount
end

function Fire()
    if rayOrigin == nil or not rayOrigin.isValid then
        Debug.LogWarning("HitscanWeapon needs a Transform ray origin")
        return
    end

    if aimCamera == nil or not aimCamera.isValid then
        Debug.LogWarning("HitscanWeapon needs a Camera reference")
        return
    end

    cooldownRemaining = math.max(0.0, secondsBetweenShots)

    if ammo > 0 then
        ammo = ammo - 1
    end

    if shotAudio ~= nil and shotAudio.isValid then
        shotAudio:play()
    end

    local origin = rayOrigin.position
    local direction = aimCamera.forward
    local hit = Game.Raycast(
        origin,
        direction.normalized,
        math.max(0.0, range),
        ignoredEntityID,
        requireCollider
    )

    if hit == nil then
        if logMisses then
            Debug.Print("Shot missed")
        end
        return
    end

    Debug.Print(
        "Hit", hit.type,
        "at distance", hit.distance,
        "position", hit.position.x, hit.position.y, hit.position.z
    )

    if hit.type == "Entity" then
        Debug.Print("Hit entity ID", hit.entityID)
    elseif hit.type == "Wall" then
        Debug.Print("Hit wall ID", hit.wallID)
    elseif hit.type == "SectorFloor" or hit.type == "SectorCeiling" then
        Debug.Print("Hit sector ID", hit.sectorID)
    end
end

function Start()
    ammo = startingAmmo
end

function Update()
    cooldownRemaining = math.max(0.0, cooldownRemaining - GameTime.deltaTime)

    if WantsToFire() and CanFire() then
        Fire()
    end
end
```


