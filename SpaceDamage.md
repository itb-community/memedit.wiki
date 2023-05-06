This page describes functions of `SpaceDamage` that have been added as part of memedit.

For a page about the SpaceDamage class functions added by the mod loader, see [SpaceDamage](https://github.com/itb-community/ITB-ModLoader/wiki/SpaceDamage).

&nbsp;

# Table of Contents

* [GetAnimState](#getanimstate)
* [GetGrappleAnim](#getgrappleanim)
* [GetGrappleTarget](#getgrappletarget)
* [GetMoveType](#getmovetype)
* [GetProjectileArt](#getprojectileart)
* [GetSource](#getsource)
* [GetType](#gettype)
* [SetAnimState](#setanimstate)
* [SetGrappleAnim](#setgrappleanim)
* [SetGrappleTarget](#setgrappletarget)
* [SetMoveType](#setmovetype)
* [SetProjectileArt](#setprojectileart)
* [SetSource](#setsource)
* [SetType](#settype)

&nbsp;

# SpaceDamage

&nbsp;

## `GetAnimState`

Signature: `number GetAnimState()`

Returns an integer defining how the animation for the SpaceDamage instance should affect the board in regards to making it busy.

| Anim State | Int | Description |
|------------|-----|-------------|
| ANIM_NO_DELAY | 1 | The board will not get busy, allowing other events to continue without delay |
| ANIM_DELAY | 2 | Makes the board busy, delaying other events until this animation has finished |

&nbsp;

Example:
```lua
local fx = SkillEffect() 
local target = Point(0,0) 
fx:AddAnimation(target, "", ANIM_DELAY) 
LOG(fx.effect:back():GetAnimState()) 
```

&nbsp;

## `GetGrappleAnim`

Signature: `string GetGrappleAnim()`

Returns the string passed in by SkillEffect():AddGrapple(...). Exactly what this string represents, is unknown.

Example:
```lua
local fx = SkillEffect() 
local source = Point(0,0) 
local target = Point(0,1) 
fx:AddGrapple(source, target, "hold") 
LOG(fx.effect:back():GetGrappleAnim()) 
```

&nbsp;

## `GetGrappleTarget`

Signature: `Point GetGrappleTarget()`

Returns the grapple target passed in by SkillEffect():AddGrapple(...).

Example:
```lua
local fx = SkillEffect() 
local source = Point(0,0) 
local target = Point(0,1) 
fx:AddGrapple(source, target, "hold") 
LOG(fx.effect:back():GetGrappleTarget()) 
```

&nbsp;

## `GetMoveType`

Signature: `number GetMoveType()`

Returns an integer representing what kind of movement should happen for SpaceDamage instances that uses a PointList to move a unit.

| Move Type | Int | Description |
|-----------|-----|-------------|
| Move | 0 | Normal movement |
| Leap | 1 | Leaps from one point to another |
| Charge | 2 | Charges from one point to another |
| Melee | 3 | SkillEffect:AddMelee sets this move type; for unknown reasons |
| Burrow | 4 | Burrows from one point to another |

&nbsp;

Example:
```lua
local fx = SkillEffect() 
local plist = PointList() 
local source = Point(0,0) 
local target = Point(0,1) 
plist:push_back(source) 
plist:push_back(target) 
fx:AddLeap(plist, ANIM_DELAY) 
LOG(fx.effect:back():GetMoveType()) 
```

&nbsp;

## `GetProjectileArt`

Signature: `string GetProjectileArt()`

Returns an string for the art used by projectiles/artilleries/etc.

&nbsp;

Example:
```lua
local fx = SkillEffect() 
local source = Point(0,0) 
local target = Point(0,1) 
local damageInstance = SpaceDamage(target) 
local projectileArt = "some/path.png" 
fx:AddProjectile(source, damageInstance, projectileArt, PROJ_DELAY) 
LOG(fx.effect:back():GetProjectileArt()) 
```

&nbsp;

## `GetSource`

Signature: `Point GetSource()`

Returns the source Point of the SpaceDamage instance.

&nbsp;

Example:
```lua
local fx = SkillEffect() 
local source = Point(0,0) 
local target = Point(0,1) 
local damageInstance = SpaceDamage(target) 
local projectileArt = "some/path.png" 
fx:AddProjectile(source, damageInstance, projectileArt, PROJ_DELAY) 
LOG(fx.effect:back():GetSource()) 
```

&nbsp;

## `GetType`

Signature: `number GetType()`

Returns the type of the SpaceDamage instance; determining for instance how to display its ProjectileArt.

| Type | Int | Description |
|------|-----|-------------|
| NONE | 0 | ProjectileArt is not displayed |
| ARTILLERY | 1 | ProjectileArt moves in an arc from the source to the target tile |
| PROJECTILE | 2 | ProjectileArt moves from the source to the target tile <br /> *Note: The game appends "_R.png" or "_L.png" to the end of the ProjectileArt string automatically, depending on the direction of the projectile* |
| UNKNOWN | 3 | ProjectileArt moves in a airstrike-like pattern |
| DROPPER | 4 | ProjectileArt drops from the sky, onto the tile |

&nbsp;

Example:
```lua
local fx = SkillEffect() 
local source = Point(0,0) 
local target = Point(0,1) 
local damageInstance = SpaceDamage(target) 
local projectileArt = "some/path.png" 
fx:AddProjectile(source, damageInstance, projectileArt, PROJ_DELAY) 
LOG(fx.effect:back():GetType()) 
```

&nbsp;

## `SetAnimState`

Signature: `void SetAnimState(number animState)`

Sets the integer retrieved by GetAnimState. <br />
(*[see GetAnimState](#getanimstate)*)

&nbsp;

Example:
```lua
local spaceDamage = SpaceDamage() 
spaceDamage:SetAnimState(1) 
LOG(spaceDamage:GetAnimState()) 
```

&nbsp;

## `SetGrappleAnim`

Signature: `void SetGrappleAnim(string grappleAnim)`

Sets the string retrieved by GetGrappleAnim. <br />
(*[see GetGrappleAnim](#getgrappleanim)*).

Example:
```lua
local spaceDamage = SpaceDamage() 
spaceDamage:SetGrappleAnim("hold") 
LOG(spaceDamage:GetGrappleAnim()) 
```

&nbsp;

## `SetGrappleTarget`

Signature: `void SetGrappleTarget(Point grappleTarget)`

Sets the Point retrieved by GetGrappleTarget. <br />
(*[see GetGrappleTarget](#getgrappletarget)*).

Example:
```lua
local spaceDamage = SpaceDamage() 
spaceDamage:SetGrappleTarget(Point(0,1)) 
LOG(spaceDamage:GetGrappleTarget()) 
```

&nbsp;

## `SetMoveType`

Signature: `void SetMoveType(number moveType)`

Sets the integer retrieved by GetMoveType. <br />
(*[see GetMoveType](#getmovetype)*).

Example:
```lua
local spaceDamage = SpaceDamage() 
spaceDamage:SetMoveType(1) 
LOG(spaceDamage:GetMoveType()) 
```

&nbsp;

## `SetProjectileArt`

Signature: `void SetProjectileArt(string projectileArt)`

Sets the string retrieved by GetProjectileArt. <br />
(*[see GetProjectileArt](#getprojectileart)*).

Example:
```lua
local spaceDamage = SpaceDamage() 
spaceDamage:SetProjectileArt("some/path.png") 
LOG(spaceDamage:GetProjectileArt()) 
```

&nbsp;

## `SetSource`

Signature: `void SetSource(Point source)`

Sets the Point retrieved by GetSource. <br />
(*[see GetSource](#getsource)*).

Example:
```lua
local spaceDamage = SpaceDamage() 
spaceDamage:SetSource(Point(0,1)) 
LOG(spaceDamage:GetSource()) 
```

&nbsp;

## `SetType`

Signature: `void SetType(number type)`

Sets the integer retrieved by GetType. <br />
(*[see GetType](#gettype)*).

Example:
```lua
local spaceDamage = SpaceDamage() 
spaceDamage:SetType(1) 
LOG(spaceDamage:GetType()) 
```

&nbsp;
