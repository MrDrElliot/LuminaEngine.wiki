# Lumina Lua Scripting API Reference

## Overview

All standard Lua packages are enabled by default:
- Base
- Package
- Coroutine
- String
- Math
- Table
- IO

## Script Lifecycle Functions

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `BeginPlay()` | None | void | Called when the script starts |
| `EndPlay()` | None | void | Called when the script ends |
| `Update(DeltaTime)` | `number` DeltaTime | void | Called every frame |
| `Teardown()` | None | void | Called during cleanup |

## Global Variables

- **Entity**: The entity that owns this script (integer)
- **Context**: The system context providing access to engine systems

## Context Functions

### Time & Debug

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `Context:GetDeltaTime()` | None | `number` | Returns time since last frame |
| `Context:GetTime()` | None | `number` | Returns current game time |
| `Context:GetUpdateStage()` | None | `number` | Returns current update stage |
| `Context:DrawDebugLine()` | *TBD* | void | Draws a debug line |
| `Context:DrawDebugBox()` | *TBD* | void | Draws a debug box |
| `Context:DrawDebugSphere()` | *TBD* | void | Draws a debug sphere |
| `Context:DrawDebugArrow()` | *TBD* | void | Draws a debug arrow |

### Physics

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `Context:ActivateBody(BodyID)` | `number` BodyID | void | Activates a physics body |
| `Context:DeactivateBody(BodyID)` | `number` BodyID | void | Deactivates a physics body |
| `Context:ChangeBodyMotionType(BodyID, NewType)` | `number` BodyID, `EBodyType` NewType | void | Changes physics body motion type |
| `Context:CastRay(Start, End, bDrawDebug, DebugDuration)` | `vec3` Start, `vec3` End, `boolean` bDrawDebug, `number` DebugDuration | `RayResult?` | Casts a ray and returns hit result |
| `Context:CastRay(Start, End, bDrawDebug, DebugDuration, LayerMask)` | `vec3` Start, `vec3` End, `boolean` bDrawDebug, `number` DebugDuration, `number` LayerMask | `RayResult?` | Casts a ray with layer mask filter |
| `Context:CastRay(Start, End, bDrawDebug, DebugDuration, LayerMask, IgnoreBody)` | `vec3` Start, `vec3` End, `boolean` bDrawDebug, `number` DebugDuration, `number` LayerMask, `number` IgnoreBody | `RayResult?` | Casts a ray ignoring specific body |
| `Context:CastSphere(Settings)` | `table` Settings | `table` | Casts a sphere and returns hit results |

### Entity Management

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `Context:GetRegistry()` | None | `registry` | Returns the entity registry |
| `Context:GetNumEntities()` | None | `number` | Returns total entity count |
| `Context:IsValidEntity()` | *TBD* | `boolean` | Checks if entity is valid |
| `Context:GetTransform()` | *TBD* | `transform` | Gets entity transform |
| `Context:Destroy()` | *TBD* | void | Destroys an entity |
| `Context:Create()` | None | `entity` | Creates a new entity at origin |
| `Context:Create(Location)` | `vec3` Location | `entity` | Creates a new entity at location |

### Entity Queries

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `Context:View(...)` | `variadic` component types | `runtime_view` | Returns entities with specified components |
| `Context:AllOf(Entity, ...)` | `entity` Entity, `variadic` component types | `boolean` | Checks if entity has all components |
| `Context:AnyOf(Entity, ...)` | `entity` Entity, `variadic` component types | `boolean` | Checks if entity has any components |

### Component Management

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `Context:Emplace(Entity, Component)` | `entity` Entity, `table` Component | `object` | Adds component to entity |
| `Context:GetUnsafe(Entity, ...)` | `entity` Entity, `variadic` component types | `variadic` | Gets components (unsafe, no validation) |
| `Context:Get(Entity, ...)` | `entity` Entity, `variadic` component types | `variadic` | Gets components (safe) |
| `Context:Remove(Entity, Component)` | `entity` Entity, `object` Component | void | Removes component from entity |

### Events

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `Context:OnConstruct(Event, Listener)` | `object` Event, `function` Listener | `meta_any` | Registers component construction listener |
| `Context:ConnectEvent(Event, Listener)` | `object` Event, `function` Listener | `meta_any` | Connects to an event |
| `Context:DispatchEvent(Event)` | `object` Event | void | Dispatches an event |

### Transform Operations

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `Context:SetActiveCamera(Entity)` | `number` Entity | void | Sets the active camera entity |
| `Context:TranslateEntity(Entity, Translation)` | `entity` Entity, `vec3` Translation | `vec3` | Translates entity by offset, returns new position |
| `Context:SetEntityLocation(Entity, Location)` | `entity` Entity, `vec3` Location | void | Sets entity world location |
| `Context:SetEntityRotation(Entity, Rotation)` | `entity` Entity, `quat` Rotation | void | Sets entity rotation |
| `Context:SetEntityScale(Entity, Scale)` | `entity` Entity, `vec3` Scale | void | Sets entity scale |
| `Context:DirtyTransform(Entity)` | `entity` Entity | void | Marks transform as dirty |
| `Context:DirtyTransform(Entity, MoveMode)` | `entity` Entity, `EMoveMode` MoveMode | void | Marks transform as dirty with move mode |
| `Context:DirtyTransform(Entity, MoveMode, bActivate)` | `entity` Entity, `EMoveMode` MoveMode, `boolean` bActivate | void | Marks transform as dirty with activation |


## Components

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>STransformComponent API Reference</h1>
<h2>Transform Getters</h2>

Function | Parameters | Return Type | Description
-- | -- | -- | --
GetTransform() | None | FTransform | Returns the transform object
GetLocation() | None | vec3 | Returns the entity's position
GetPosition() | None | vec3 | Returns the entity's position (alias for GetLocation)
GetRotation() | None | quat | Returns the entity's rotation as quaternion
GetScale() | None | vec3 | Returns the entity's scale
MaxScale() | None | number | Returns the maximum scale component
GetRotationAsEuler() | None | vec3 | Returns rotation as Euler angles in degrees


<h2>Usage Example</h2>
<pre><code class="language-lua">-- Get the transform component
local transform = Context:Get(Entity, STransformComponent)

-- Move forward
local forward = transform:GetForward()
transform:Translate(forward * 5.0)

-- Rotate
transform:AddYaw(45.0)

-- Set position
transform:SetLocation({x = 0, y = 10, z = 0})
</code></pre></body></html><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SCharacterControllerComponent API Reference</h1>
<h2>Input Functions</h2>

Function | Parameters | Return Type | Description
-- | -- | -- | --
AddMovementInput(Move) | vec3 Move | void | Adds movement input (accumulates)
AddLookInput(Look) | vec2 Look | void | Adds look/rotation input (accumulates)
Jump() | None | void | Sets jump pressed flag


<h2>Usage Example</h2>
<pre><code class="language-lua">-- Get the character controller component
local controller = Context:Get(Entity, SCharacterControllerComponent)

-- Add movement input (WASD-style)
local moveDir = {x = 1, y = 0, z = 0}
controller:AddMovementInput(moveDir)

-- Add look input (mouse delta)
local lookDelta = {x = mouseDeltaX, y = mouseDeltaY}
controller:AddLookInput(lookDelta)

-- Jump
if spacePressed then
    controller:Jump()
end

-- Read accumulated input
local currentMove = controller.MoveInput
local currentLook = controller.LookInput
local isJumping = controller.bJumpPressed
</code></pre></body></html><!--EndFragment-->
</body>
</html>

# SCharacterPhysicsComponent API Reference

## Functions

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `GetBodyID()` | None | `number` | Returns the physics body ID |

## Properties (Editable)

| Property | Type | Default | Category | Description |
|----------|------|---------|----------|-------------|
| `HalfHeight` | `number` | 1.8 | Collision | Half the height of the character capsule |
| `Radius` | `number` | 1.0 | Collision | Radius of the character capsule |
| `Mass` | `number` | 70.0 | Physics | Mass of the character in kg |
| `MaxStrength` | `number` | 100.0 | Physics | Maximum strength for pushing objects |
| `MaxSlopeAngle` | `number` | 45.0 | Physics | Maximum walkable slope angle in degrees |
| `StepHeight` | `number` | 0.4 | Physics | Maximum height the character can step up |

---

# SCharacterMovementComponent API Reference

## Properties (Editable)

### Movement

| Property | Type | Default | Range | Description |
|----------|------|---------|-------|-------------|
| `MoveSpeed` | `number` | 5.0 | >= 0.0 | Maximum movement speed |
| `Acceleration` | `number` | 10.0 | >= 0.0 | Rate of speed increase |
| `Deceleration` | `number` | 8.0 | >= 0.0 | Rate of speed decrease |
| `AirControl` | `number` | 0.3 | >= 0.0 | Movement control while airborne (0-1) |
| `GroundFriction` | `number` | 8.0 | >= 0.0 | Friction applied when grounded |
| `JumpSpeed` | `number` | 8.0 | >= 0.0 | Vertical velocity when jumping |
| `RotationRate` | `number` | 10.0 | 0.0 - 1000.0 | Speed of rotation changes |
| `MaxJumpCount` | `number` | 1 | >= 0 | Maximum number of jumps (1 = no double jump) |

### Gravity

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Gravity` | `number` | -9.81 | Gravity acceleration (negative = down) |

### Rotation

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `bUseControllerRotation` | `boolean` | false | Match rotation to controller input |
| `bOrientRotationToMovement` | `boolean` | false | Automatically face movement direction |

## Properties (Read-Only)

| Property | Type | Description |
|----------|------|-------------|
| `Velocity` | `vec3` | Current velocity vector (Visible in editor) |
| `bGrounded` | `boolean` | Whether character is on the ground |
| `JumpCount` | `number` | Number of jumps performed (resets on ground) |

## Usage Example

```lua
-- Get components
local movement = Context:Get(Entity, SCharacterMovementComponent)
local physics = Context:Get(Entity, SCharacterPhysicsComponent)

-- Configure movement
movement.MoveSpeed = 8.0
movement.JumpSpeed = 10.0
movement.MaxJumpCount = 2  -- Enable double jump
movement.bOrientRotationToMovement = true

-- Configure physics
physics.Radius = 0.5
physics.HalfHeight = 1.0
physics.Mass = 80.0

-- Check state
if movement.bGrounded then
    print("On ground, velocity: ", movement.Velocity)
end

-- Get body ID for physics operations
local bodyID = physics:GetBodyID()
Context:ActivateBody(bodyID)
```

# SInputComponent API Reference

## Mouse Position

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `GetMouseX()` | None | `number` | Returns current mouse X position |
| `GetMouseY()` | None | `number` | Returns current mouse Y position |
| `GetMouseDeltaX()` | None | `number` | Returns mouse X movement since last frame |
| `GetMouseDeltaY()` | None | `number` | Returns mouse Y movement since last frame |

## Keyboard Input

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `GetKeyState(KeyCode)` | `EKeyCode` KeyCode | `EKeyState` | Returns raw key state (Up/Down/Repeated) |
| `IsKeyDown(KeyCode)` | `EKeyCode` KeyCode | `boolean` | True if key is currently held down |
| `IsKeyUp(KeyCode)` | `EKeyCode` KeyCode | `boolean` | True if key is not pressed |
| `IsKeyPressed(KeyCode)` | `EKeyCode` KeyCode | `boolean` | True only on the frame key was pressed |
| `IsKeyRepeated(KeyCode)` | `EKeyCode` KeyCode | `boolean` | True if key is being held (repeated) |

## Mouse Input

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `GetMouseButtonState(MouseCode)` | `EMouseCode` MouseCode | `EMouseState` | Returns raw mouse button state |
| `IsMouseButtonDown(MouseCode)` | `EMouseCode` MouseCode | `boolean` | True if mouse button is pressed |
| `IsMouseButtonUp(MouseCode)` | `EMouseCode` MouseCode | `boolean` | True if mouse button is not pressed |

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `bInputEnabled` | `boolean` | false | Whether input is enabled for this component |

## Usage Example

```lua
-- Get input component
local input = Context:Get(Entity, SInputComponent)

-- Enable input
input.bInputEnabled = true

-- Check keyboard input
if input:IsKeyPressed(EKeyCode.Space) then
    print("Space just pressed!")
end

if input:IsKeyDown(EKeyCode.W) then
    print("W is held down")
end

-- Check mouse input
if input:IsMouseButtonDown(EMouseCode.Left) then
    print("Left mouse button pressed")
end

-- Get mouse movement for camera control
local mouseDeltaX = input:GetMouseDeltaX()
local mouseDeltaY = input:GetMouseDeltaY()

-- Get absolute mouse position
local mouseX = input:GetMouseX()
local mouseY = input:GetMouseY()
```

## Key States

- **Down**: Key is currently pressed (includes first frame and held)
- **Up**: Key is not pressed
- **Pressed**: Key was just pressed this frame (one-shot)
- **Repeated**: Key is being held down (continuous after initial press)


# SHealthComponent API Reference

## Functions

| Function | Parameters | Return Type | Description |
|----------|-----------|-------------|-------------|
| `ApplyDamage(Damage)` | `number` Damage | void | Reduces health by damage amount |
| `GiveHealth(NewHealth)` | `number` NewHealth | void | Adds health, clamped between 0 and MaxHealth |

## Properties (Editable)

| Property | Type | Default | Category | Description |
|----------|------|---------|----------|-------------|
| `Health` | `number` | 100.0 | Health | Current health value |
| `MaxHealth` | `number` | 100.0 | Health | Maximum health value |

## Usage Example

```lua
-- Get health component
local health = Context:Get(Entity, SHealthComponent)

-- Configure health
health.MaxHealth = 150.0
health.Health = 150.0

-- Take damage
health:ApplyDamage(25.0)

-- Heal
health:GiveHealth(10.0)  -- Automatically clamped to MaxHealth

-- Check if dead
if health.Health <= 0 then
    print("Entity is dead!")
    Context:Destroy(Entity)
end

-- Check health percentage
local healthPercent = (health.Health / health.MaxHealth) * 100
print("Health: " .. healthPercent .. "%")
```

# SPointLightComponent API Reference

## Properties (Editable)

| Property | Type | Default | Category | Range | Description |
|----------|------|---------|----------|-------|-------------|
| `LightColor` | `vec3` | (1, 1, 1) | Light | - | RGB color of the light |
| `Intensity` | `number` | 10.0 | Light | >= 0.0 | Brightness of the light |
| `Attenuation` | `number` | 10.0 | Light | - | Distance over which light fades |
| `Falloff` | `number` | 0.8 | Light | - | Rate of light falloff |
| `bCastShadows` | `boolean` | false | Shadows | - | Whether light casts shadows |

## Usage Example

```lua
local pointLight = Context:Get(Entity, SPointLightComponent)

-- Set warm orange light
pointLight.LightColor = {x = 1.0, y = 0.6, z = 0.3}
pointLight.Intensity = 15.0
pointLight.Attenuation = 20.0
pointLight.bCastShadows = true
```

---

# SSpotLightComponent API Reference

## Properties (Editable)

| Property | Type | Default | Category | Range | Description |
|----------|------|---------|----------|-------|-------------|
| `LightColor` | `vec3` | (1, 1, 1) | Light | - | RGB color of the light |
| `Intensity` | `number` | 10.0 | Light | 0.0 - 1000.0 | Brightness of the light |
| `InnerConeAngle` | `number` | 20.0 | Light | >= 0.0 | Inner cone angle in degrees (full brightness) |
| `OuterConeAngle` | `number` | 30.0 | Light | >= 0.0 | Outer cone angle in degrees (falloff edge) |
| `Attenuation` | `number` | 10.0 | Light | >= 0.0 | Distance over which light fades |
| `Falloff` | `number` | 0.8 | Light | - | Rate of light falloff |
| `bCastShadows` | `boolean` | false | Shadows | - | Whether light casts shadows |
| `ShadowBias` | `number` | 0.005 | Shadows | - | Bias to prevent shadow acne |
| `ShadowRadius` | `number` | 1.0 | Shadows | - | Softness of shadow edges |
| `bVolumetric` | `boolean` | false | Advanced | - | Enable volumetric lighting (light shafts) |
| `VolumetricIntensity` | `number` | 0.5 | Advanced | - | Intensity of volumetric effect |

## Usage Example

```lua
local spotLight = Context:Get(Entity, SSpotLightComponent)

-- Create flashlight effect
spotLight.LightColor = {x = 1.0, y = 0.95, z = 0.9}
spotLight.Intensity = 50.0
spotLight.InnerConeAngle = 15.0
spotLight.OuterConeAngle = 25.0
spotLight.Attenuation = 30.0
spotLight.bCastShadows = true
spotLight.bVolumetric = true
spotLight.VolumetricIntensity = 0.8
```

---

# SDirectionalLightComponent API Reference

## Properties (Editable)

| Property | Type | Default | Category | Range | Description |
|----------|------|---------|----------|-------|-------------|
| `Color` | `vec3` | (1, 1, 1) | Light | - | RGB color of the light |
| `Direction` | `vec3` | (0, 0.3, 0.8) | Light | - | Direction the light points (normalized) |
| `Intensity` | `number` | 2.5 | Light | >= 0.0 | Brightness of the light |
| `bCastShadows` | `boolean` | true | - | - | Whether light casts shadows |

## Usage Example

```lua
local dirLight = Context:Get(Entity, SDirectionalLightComponent)

-- Create sunset lighting
dirLight.Color = {x = 1.0, y = 0.7, z = 0.5}
dirLight.Direction = {x = 0.5, y = -0.5, z = 0.7}
dirLight.Intensity = 3.0
dirLight.bCastShadows = true
```

## Notes

- **Point Light**: Omnidirectional light emanating from a point
- **Spot Light**: Cone-shaped light (like a flashlight or stage light)
- **Directional Light**: Parallel light rays (like the sun), direction matters but position doesn't

## Notes

- **Entity**: Entities are represented as integers in Lua
- **vec3**: 3D vector (glm::vec3)
- **quat**: Quaternion rotation (glm::quat)
- **Variadic arguments**: Functions accepting `...` can take multiple arguments of the same type
- **Overloaded functions**: Some functions have multiple signatures with optional parameters