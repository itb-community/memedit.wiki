This page describes functions of `Pawn` that have been added or changed as part of memedit.

- For a page about the `Pawn` class as defined in vanilla version of the game, see [Vanilla Pawn](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn)
- For a page about the `Pawn` class functions added by the mod loader, see [Pawn](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn).

&nbsp;

# Table of Contents

* [Pawn](#Pawn)
    * [AddWeapon](#AddWeapon)
	    - Orig func moved -> [AddWeaponVanilla](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn#addweapon)
    * [GetArmedWeaponType](#GetArmedWeaponType)
	    - Orig func moved -> [GetArmedWeaponVanilla](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#GetArmedWeapon)
	    - Alias `GetArmedWeapon`
    * [GetBaseWeaponTypes](#GetBaseWeaponTypes)
	    - Orig func moved -> [GetEquippedWeaponsVanilla](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#GetEquippedWeapons)
	    - Alias `GetEquippedWeapons`
    * [GetClass](#GetClass)
    * [GetCustomAnim](#GetCustomAnim)
    * [GetDefaultFaction](#GetDefaultFaction)
    * [GetImageOffset](#GetImageOffset)
    * [GetImpactMaterial](#GetImpactMaterial)
    * [GetLeader](#GetLeader)
    * [GetMaxBaseHealth](#GetMaxBaseHealth)
    * [GetMaxHealth](#GetMaxHealth)
    * [GetMutation](#GetMutation)
    * [GetOwner](#GetOwner)
    * [GetPoweredWeaponTypes](#GetPoweredWeaponTypes)
	    - Orig func moved -> [GetPoweredWeaponsVanilla](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#GetPoweredWeapons)
	    - Alias `GetPoweredWeapons`
    * [GetQueuedTarget](#GetQueuedTarget)
    * [GetUndoLoc](#GetUndoLoc)
    * [GetWeaponBaseType](#GetWeaponBaseType)
    * [GetWeaponClass](#GetWeaponClass)
    * [GetWeaponCount](#GetWeaponCount)
    * [GetWeaponLimitedRemaining](#GetWeaponLimitedRemaining)
    * [GetWeaponLimitedUses](#GetWeaponLimitedUses)
    * [GetWeaponType](#GetWeaponType)
    * [IsBaseWeaponTypeEquipped](#IsBaseWeaponTypeEquipped)
	    - Orig func moved -> [IsWeaponEquippedVanilla](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#IsWeaponEquipped)
	    - Alias `IsWeaponEquipped`
    * [IsInvisible](#IsInvisible)
    * [IsJumper](#IsJumper)
    * [IsMassive](#IsMassive)
    * [IsMinor](#IsMinor)
    * [IsMissionCritical](#IsMissionCritical)
    * [IsMovementSpent](#IsMovementSpent)
    * [IsMutation](#IsMutation)
    * [IsNeutral](#IsNeutral)
    * [IsPushable](#IsPushable)
    * [IsSpaceColor](#IsSpaceColor)
    * [IsTeleporter](#IsTeleporter)
    * [IsWeaponTypePowered](#IsWeaponTypePowered)
	    - Orig func moved -> [IsWeaponPoweredVanilla](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#IsWeaponPowered)
	    - Alias `IsWeaponPowered`
    * [RemoveWeapon](#RemoveWeapon)
    * [SetAcid](#SetAcid)
    * [SetBoosted](#SetBoosted)
    * [SetClass](#SetClass)
    * [SetCorpse](#SetCorpse)
    * [SetDefaultFaction](#SetDefaultFaction)
    * [SetFlying](#SetFlying)
    * [SetFrozen](#SetFrozen)
    * [SetImageOffset](#SetImageOffset)
    * [SetImpactMaterial](#SetImpactMaterial)
    * [SetJumper](#SetJumper)
    * [SetLeader](#SetLeader)
    * [SetMassive](#SetMassive)
    * [SetMaxBaseHealth](#SetMaxBaseHealth)
    * [SetMaxHealth](#SetMaxHealth)
    * [SetMech](#SetMech)
    * [SetMinor](#SetMinor)
    * [SetMovementSpent](#SetMovementSpent)
    * [SetMoveSpeed](#SetMoveSpeed)
    * [SetOwner](#SetOwner)
    * [SetPushable](#SetPushable)
    * [SetQueuedTarget](#SetQueuedTarget)
    * [SetShield](#SetShield)
    * [SetSpaceColor](#SetSpaceColor)
    * [SetTeleporter](#SetTeleporter)
    * [SetUndoLoc](#SetUndoLoc)
    * [SetWeaponClass](#SetWeaponClass)
    * [SetWeaponLimitedRemaining](#SetWeaponLimitedRemaining)
    * [SetWeaponLimitedUses](#SetWeaponLimitedUses)

&nbsp;

# Pawn

&nbsp;

## `AddWeapon`

- `void` &nbsp; `Pawn:AddWeapon(weaponId, forceEnable)`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn#addweapon) moved to `AddWeaponVanilla`

&nbsp;
When using the original function, the added weapon will be hidden unless it costs 0 cores, and is of the same class as the unit.
If the additional optional parameter `forceEnable` is `true` the weapon will be enabled by setting its core cost to zero and matching the class of the unit.

Example:
```lua
local pawn = Board:GetPawn(0) 

pawn:AddWeapon("Brute_Tankmech", true) 
```

&nbsp;

## `GetArmedWeaponType`

- `string` &nbsp; `Pawn:GetArmedWeaponType()`
- Alias `GetArmedWeapon`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#GetArmedWeapon) moved to `GetArmedWeaponVanilla`

&nbsp;
Looks up the armed weapon using memedit to get current values, instead of relying on save data which can be out of date.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s is currently arming %s",
	pawn:GetMechName(),
	tostring(pawn:GetArmedWeaponType())
)
```

&nbsp;

## `GetBaseWeaponTypes`

- `table` &nbsp; `Pawn:GetBaseWeaponTypes()`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#GetEquippedWeapons) moved to `GetEquippedWeaponsVanilla`
- Alias `GetEquippedWeapons`

&nbsp;
Looks up the unit's weapons using memedit to get current values, instead of relying on save data which can be out of date.

Example:
```lua
local pawn = Board:GetPawn(0) 
local weapons = pawn:GetBaseWeaponTypes() 
local primary = weapons[1] 
local secondary = weapons[2] 

LOGF("Pawn %s's equipped base weapons are %s and %s",
	pawn:GetMechName(),
	tostring(primary),
	tostring(secondary)
)
```

&nbsp;

## `GetClass`

- `string` &nbsp; `Pawn:GetClass()`

&nbsp;
Returns the unit's current class. This could be different from the class of the unit's type, if it has been changed with [SetClass](SetClass).

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s's class is %s",
	pawn:GetMechName(),
	tostring(pawn:GetClass())
)
```

&nbsp;

## `GetCustomAnim`

- `string` &nbsp; `Pawn:GetCustomAnim()`

&nbsp;
Returns the unit's current custom animation. By default this should be `""`, if it has not been changed with [SetCustomAnim](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn#setcustomanim)

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s's custom animation is %s",
	pawn:GetMechName(),
	tostring(pawn:GetCustomAnim())
)
```

&nbsp;

## `GetDefaultFaction`

- `number` &nbsp; `Pawn:GetDefaultFaction()`

&nbsp;
Returns the unit's default faction.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s's default faction is %s",
	pawn:GetMechName(),
	tostring(pawn:GetDefaultFaction())
)
```

&nbsp;

## `GetImageOffset`

- `number` &nbsp; `Pawn:GetImageOffset()`

&nbsp;
Returns the pawn's image offset, defining which row of the unit's sprite-sheet it should use.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s has image offset %s",
	pawn:GetMechName(),
	pawn:GetImageOffset()
)
```

&nbsp;

## `GetImpactMaterial`

- `number` &nbsp; `Pawn:GetImpactMaterial()`

&nbsp;
Returns the pawn's impact material.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s has impact material %s",
	pawn:GetMechName(),
	pawn:GetImpactMaterial()
)
```

&nbsp;

## `GetLeader`

- `number` &nbsp; `Pawn:GetLeader()`

&nbsp;
Returns the pawn's psion ability integer. By default all units have the constant `LEADER_NONE`.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s has psion ability integer %s",
	pawn:GetMechName(),
	pawn:GetLeader()
)
```

&nbsp;

## `GetMaxBaseHealth`

- `number` &nbsp; `Pawn:GetMaxBaseHealth()`

&nbsp;
Returns the unit's maximum base health.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s has %s max base health",
	pawn:GetMechName(),
	pawn:GetMaxBaseHealth()
)
```

&nbsp;

## `GetMaxHealth`

- `number` &nbsp; `Pawn:GetMaxHealth()`

&nbsp;
Returns the pawn's maximum health.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s has %s max health",
	pawn:GetMechName(),
	pawn:GetMaxHealth()
)
```

&nbsp;

## `GetMutation`

Overrides the modloader's `Pawn:GetMutation` function (see [wiki](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#getmutation)) using memedit to check the mutation value, rather than checking the board for present psions.

&nbsp;

## `GetOwner`

- `number` &nbsp; `Pawn:GetOwner()`

&nbsp;
Returns the id of the pawn's owner.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s has owner with id %s",
	pawn:GetMechName(),
	tostring(pawn:GetOwner())
)
```

&nbsp;

## `GetPoweredWeaponTypes`

- `table` &nbsp; `Pawn:GetPoweredWeaponTypes()`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#GetPoweredWeapons) moved to `GetPoweredWeapons`
- Alias `GetPoweredWeapons`

&nbsp;
Looks up the unit's weapons using memedit to get current values, instead of relying on save data which can be out of date.

Example:
```lua
local pawn = Board:GetPawn(0) 
local weapons = pawn:GetPoweredWeaponTypes() 
local weapon1 = weapons[1] 
local weapon2 = weapons[2] 

LOGF("Pawn %s's powered weapons are %s and %s",
	pawn:GetMechName(),
	tostring(weapon1),
	tostring(weapon2)
)
```

&nbsp;

## `GetQueuedTarget`

- `Point` &nbsp; `Pawn:GetQueuedTarget()`

&nbsp;
_Missing description - please fill this in if you know the answer._

Example:
```lua
-- Missing example
```

&nbsp;

## `GetUndoLoc`

- `Point` &nbsp; `Pawn:GetUndoLoc()`

&nbsp;
Returns the location the unit will end up in if the pawn's Undo Move is used.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s's undo location is %s",
	pawn:GetMechName(),
	pawn:GetUndoLoc():GetString(),
)
```

&nbsp;

## `GetWeaponBaseType`

- `string` &nbsp; `Pawn:GetWeaponBaseType(weaponIndex)`

&nbsp;
Returns the base type of the weapon at the specified index.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s's weapon at index %s has base type %s",
	pawn:GetMechName(),
	weaponIndex,
	pawn:GetWeaponBaseType(weaponIndex),
)
```

&nbsp;

## `GetWeaponClass`

- `string` &nbsp; `Pawn:GetWeaponClass(weaponIndex)`

&nbsp;
Returns the class of the weapon at the specified index.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s's weapon at index %s has class %s",
	pawn:GetMechName(),
	weaponIndex,
	pawn:GetWeaponClass(weaponIndex),
)
```

&nbsp;

## `GetWeaponCount`

- `number` &nbsp; `Pawn:GetWeaponCount()`

&nbsp;
Returns the pawn's number of weapons.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s has %s weapons",
	pawn:GetMechName(),
	pawn:GetWeaponCount(),
)
```

&nbsp;

## `GetWeaponLimitedRemaining`

- `number` &nbsp; `Pawn:GetWeaponLimitedRemaining(weapon_index)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `weapon_index` | number | The index of the weapon we want to check. Usually 1 or 2 |

&nbsp;
Returns the remaining limited uses of the pawn's wepaon in the specified index. Only applicable for limited use weapons.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn's weapon index 1 has %s uses remaining", pawn:GetWeaponLimitedRemaining(1))
```

&nbsp;

## `GetWeaponLimitedUses`

- `number` &nbsp; `Pawn:GetWeaponLimitedUses(weapon_index)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `weapon_index` | number | The index of the weapon we want to check. Usually 1 or 2 |

&nbsp;
Returns the max limited uses of the pawn's wepaon in the specified index. Only applicable for limited use weapons.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn's weapon index 1 has %s uses in total", pawn:GetWeaponLimitedUses(1))
```

&nbsp;

## `GetWeaponType`

- `string` &nbsp; `Pawn:GetWeaponType(weaponIndex)`

&nbsp;
Returns the current type of the weapon at the specified index. (includes upgrades)

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s's weapon at index %s has type %s",
	pawn:GetMechName(),
	weaponIndex,
	pawn:GetWeaponType(weaponIndex),
)
```

&nbsp;

## `IsBaseWeaponTypeEquipped`

- `boolean` &nbsp; `Pawn:IsBaseWeaponTypeEquipped()`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#IsWeaponEquipped) moved to `IsWeaponEquippedVanilla`
- Alias `IsWeaponEquipped`

&nbsp;
Looks up the unit's weapons using memedit to get current values, instead of relying on save data which can be out of date.

Example:
```lua
local pawn = Board:GetPawn(0) 
local skill = "Prime_Punchmech" 

LOGF("Pawn %s is equipped with %s is %s",
	pawn:GetMechName(),
	skill,
	tostring(pawn:IsBaseWeaponTypeEquipped(skill)),
)
```

&nbsp;

## `IsInvisible`

- `boolean` &nbsp; `Pawn:IsInvisible()`

&nbsp;
Returns `true` if the pawn is invisible. `false` otherwise.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s is invisible is %s",
	pawn:GetMechName(),
	tostring(pawn:IsInvisible()),
)
```

&nbsp;

## `IsJumper`

- `boolean` &nbsp; `Pawn:IsJumper()`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn#isjumper) moved to `IsJumperVanilla`

&nbsp;
Returns `true` if the pawn is a Jumper. `false` otherwise.

*Note: Uses memdit to check the unit object instance instead of the unit type.*

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s is a Jumper is %s",
	pawn:GetMechName(),
	tostring(pawn:IsJumper()),
)
```

&nbsp;

## `IsMassive`

- `boolean` &nbsp; `Pawn:IsMassive()`

&nbsp;
Returns `true` if the pawn is Massive. `false` otherwise.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s is Massive is %s",
	pawn:GetMechName(),
	tostring(pawn:IsMassive()),
)
```

&nbsp;

## `IsMinor`

- `boolean` &nbsp; `Pawn:IsMinor()`

&nbsp;
Returns `true` if the pawn is Minor. `false` otherwise.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s is Minor is %s",
	pawn:GetMechName(),
	tostring(pawn:IsMinor()),
)
```

&nbsp;

## `IsMissionCritical`

- `boolean` &nbsp; `Pawn:IsMissionCritical()`

&nbsp;
Returns `true` if the pawn has MissionCritical toggled on. `false` otherwise.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s is MissionCritical is %s",
	pawn:GetMechName(),
	tostring(pawn:IsMissionCritical()),
)
```

&nbsp;

## `IsMovementSpent`

- `boolean` &nbsp; `Pawn:IsMovementSpent()`

&nbsp;
Returns `true` if the pawn has spent its movement. `false` otherwise.

*Note: a pawn must have both not spent its movement as well as be active to be able to move.*

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s has spent its movement is %s",
	pawn:GetMechName(),
	tostring(pawn:IsMovementSpent()),
)
```

&nbsp;

## `IsMutation`

Overrides the modloader's `Pawn:IsMutation` function (see [wiki](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#ismutation)) using memedit to check the mutation value being compared, rather than checking the board for present psions.

&nbsp;

## `IsNeutral`

- `boolean` &nbsp; `Pawn:IsNeutral()`

&nbsp;
Returns `true` if the pawn is neutral. `false` otherwise.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s is neutral is %s",
	pawn:GetMechName(),
	tostring(pawn:IsNeutral()),
)
```

&nbsp;

## `IsPushable`

- `boolean` &nbsp; `Pawn:IsPushable()`

&nbsp;
Returns `true` if the pawn is pushable. `false` otherwise.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s is pushable is %s",
	pawn:GetMechName(),
	tostring(pawn:IsPushable()),
)
```

&nbsp;

## `IsSpaceColor`

- `boolean` &nbsp; `Pawn:IsSpaceColor()`

&nbsp;
Returns `true` if the pawn colors its occupying tile. `false` otherwise.

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s colors its occupying tile is %s",
	pawn:GetMechName(),
	tostring(pawn:IsSpaceColor()),
)
```

&nbsp;

## `IsTeleporter`

- `boolean` &nbsp; `Pawn:IsTeleporter()`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn#isteleporter) moved to `IsTeleporterVanilla`

&nbsp;
Returns `true` if the pawn is a Teleporter. `false` otherwise.

*Note: Uses memdit to check the unit object instance instead of the unit type.*

Example:
```lua
local pawn = Board:GetPawn(0) 

LOGF("Pawn %s is a Teleporter is %s",
	pawn:GetMechName(),
	tostring(pawn:IsTeleporter()),
)
```

&nbsp;

## `IsWeaponTypePowered`

- `boolean` &nbsp; `Pawn:IsWeaponTypePowered()`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/Pawn#IsWeaponPowered) moved to `IsWeaponPoweredVanilla`
- Alias `IsWeaponPowered`

&nbsp;
Looks up the unit's weapons using memedit to get current values, instead of relying on save data which can be out of date.

Example:
```lua
local pawn = Board:GetPawn(0) 
local skill = "Prime_Punchmech_A" 

LOGF("Pawn %s is equipped with powered %s is %s",
	pawn:GetMechName(),
	skill,
	tostring(pawn:IsWeaponTypePowered(skill)),
)
```

&nbsp;

## `RemoveWeapon`

- `void` &nbsp; `Pawn:RemoveWeapon(weaponIndex)`

&nbsp;
Removes the unit's weapon at the specified weaponIndex, and moves all weapons at indexes above this one index up to fill in the gap.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:RemoveWeapon(1)
```

&nbsp;

## `SetAcid`

- `void` &nbsp; `Pawn:SetAcid(acid, no_animation)`
- `void` &nbsp; `Pawn:SetAcid(acid)`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn#setacid) moved to `SetAcidVanilla`

| Argument name | Type | Description |
|---------------|------|-------------|
| `acid` | boolean | Whether to apply or remove acid |
| `no_animation` | boolean | Whether to skip animation and sound |

&nbsp;
Same as the original function, but with an additional option argument `no_animation`; which if set to `true` skips all sound and animation and applies the effect immediately.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetAcid(true, true)
```

&nbsp;

## `SetBoosted`

- `void` &nbsp; `Pawn:SetBoosted(boosted)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `boosted` | boolean | Whether to apply or remove boosted |

&nbsp;
Sets/unsets whether the unit is boosted; making its weapon deal more damage.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetBoosted(true)
```

&nbsp;

## `SetClass`

- `void` &nbsp; `Pawn:SetClass(class)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `class` | string | The class to set |

&nbsp;
Sets the unit's class.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetClass("Brute")
```

&nbsp;

## `SetCorpse`

- `void` &nbsp; `Pawn:SetCorpse(corpse)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `corpse` | boolean | Whether to apply or remove corpse |

&nbsp;
Sets/unsets whether a unit will leave a corpse when killed.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetCorpse(false)
```

&nbsp;

## `SetDefaultFaction`

- `void` &nbsp; `Pawn:SetDefaultFaction(faction)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `faction` | number | Which faction to set |

&nbsp;
Sets the unit's default faction.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetFaction(FACTION_BOTS)
```

&nbsp;

## `SetFlying`

- `void` &nbsp; `Pawn:SetFlying()`

| Argument name | Type | Description |
|---------------|------|-------------|
| `flying` | boolean | Whether to add or remove flying |

&nbsp;
Sets or removes the pawn's flying state, as by the specified value.

Example:
```lua
local pawn = Game:GetPawn(0) 
pawn:SetFlying(true)
```

&nbsp;

## `SetFrozen`

- `void` &nbsp; `Pawn:SetFrozen(frozen, no_animation)`
- `void` &nbsp; `Pawn:SetFrozen(frozen)`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn#setfrozen) moved to `SetFrozenVanilla`

| Argument name | Type | Description |
|---------------|------|-------------|
| `frozen` | boolean | Whether to apply or remove frozen |
| `no_animation` | boolean | Whether to skip animation and sound |

&nbsp;
Same as the original function, but with an additional option argument `no_animation`; which if set to `true` skips all sound and animation and applies the effect immediately.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetFrozen(true, true)
```

&nbsp;

## `SetImageOffset`

- `void` &nbsp; `Pawn:SetImageOffset(imageOffset)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `imageOffset` | number | Which image offset to set |

&nbsp;
Sets the unit's image offset, defining which row of the unit's sprite-sheet it should use.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetImageOffset(1)
```

&nbsp;

## `SetImpactMaterial`

- `void` &nbsp; `Pawn:SetImpactMaterial(impactMaterial)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `impactMaterial` | number | Which impactmaterial to set |

&nbsp;
Sets the unit's impact material, defining which impact sounds will play when the unit is hit.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetImpactMaterial(IMPACT_INSECT)
```

&nbsp;

## `SetJumper`

- `void` &nbsp; `Pawn:SetJumper(jumper)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `jumper` | boolean | Whether to make the pawn a Jumper, or to remove that ability |

&nbsp;
Changes the unit's movement type to that of a Jumper if `jumper` is `true`, or removes that ability if `false`.

Example:
```lua
local pawn = Game:GetPawn(0) 
pawn:SetJumper(true)
```

&nbsp;

## `SetMassive`

- `void` &nbsp; `Pawn:SetMassive(massive)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `massive` | boolean | Whether to make the pawn Massive, or to remove that status |

&nbsp;
Changes the unit to Massive if `massive` is `true`, or removes Massive from the unit if `false`.

*Massive units can stand in water without getting killed*

Example:
```lua
local pawn = Game:GetPawn(0) 
pawn:SetMassive(false)
```

&nbsp;

## `SetMaxBaseHealth`

- `void` &nbsp; `Pawn:SetMaxBaseHealth(maxBaseHealth)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `maxBaseHealth` | number | The maximum base health to set |

&nbsp;
Sets the pawn's base maximum health to the specified amount.

When in a mission, the base max health does not affect the mech on the board.

When out of mission, the base max health will modify the pawn's maximum health, so the pawn will spawn with increased health when starting a new mission.

Example:
```lua
local pawn = Game:GetPawn(0) 
pawn:SetMaxBaseHealth(2)
```

&nbsp;

## `SetMaxHealth`

- `void` &nbsp; `Pawn:SetMaxHealth(maxHealth)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `maxHealth` | number | The maximum health to set |

&nbsp;
Sets the pawn's maximum health to the specified amount.

When out of mission, the maximum health does not affect the mech.

When in a mission, the max health will modify the pawn's maximum health.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetMaxHealth(2)
```

&nbsp;

## `SetMech`

- `void` &nbsp; `Pawn:SetMech(mech)`
- `void` &nbsp; `Pawn:SetMech()`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn#setmech) moved to `SetMechVanilla`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mech` | boolean | Whether to change the pawn to a mech, or remove that status |

&nbsp;
Changes the pawn to be considered a mech if `mech` is `true`, or removes that classification if `false`, or calls the original function if the argument is left blank.

Due to how the game will very quickly crash with more or less mechs than exactly `3`, this function will not allow setting more than `3` pawns to mechs.

There may be times when forcing a unit to be either a mech or a non-mech can be helpful, which is why this functionality is exposed.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetMech(true)
```

&nbsp;

## `SetMinor`

- `void` &nbsp; `Pawn:SetMinor(minor)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `minor` | boolean | Whether to make the pawn Minor, or to remove that status |

&nbsp;
Sets or removes the unit's Minor state, as by the specified value.

*Minor units don't give experience when killed; don't burrow underground when escaping; and don't count as a unit for spawning purposes.*

Example:
```lua
local pawn = Game:GetPawn(0) 
pawn:SetMinor(false)
```

&nbsp;

## `SetMovementSpent`

- `void` &nbsp; `Pawn:SetMovementSpent(movementSpent)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `movementSpent` | boolean | Whether to disable or enable movement |

&nbsp;
Spends the unit's movement if `true`, or unspends it if `false`.

*Note: a pawn must have both not spent its movement as well as be active to be able to move.*

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetMovementSpent(true)
```

&nbsp;

## `SetOwner`

- `void` &nbsp; `Pawn:SetOwner(pawnId)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the unit to set as owner |

&nbsp;
Sets the owner of the unit to the unit with the specified id.

A unit owned by a mech will be displayed next on the left hand side of the screen.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetOwner(1)
```

&nbsp;

## `SetPushable`

- `void` &nbsp; `Pawn:SetPushable(pawnId)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pushable` | boolean | Whether to make the unit pushable or unpushable |

&nbsp;
Makes the unit pushable if `pushable` is `true`, or unpushable if `false`. In-game, a unit that is unpushable is refered to as being `Stable`.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetPushable(false)
```

&nbsp;

## `SetQueuedTarget`

- `void` &nbsp; `Pawn:SetQueuedTarget(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The point to queue the attack |

&nbsp;
Changes the queued target of a unit to the specified location.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetQueuedTarget(Point(0,0))
```

&nbsp;

## `SetShield`

- `void` &nbsp; `Pawn:SetShield(shield, no_animation)`
- `void` &nbsp; `Pawn:SetShield(shield)`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Pawn#setshield) moved to `SetShieldVanilla`

| Argument name | Type | Description |
|---------------|------|-------------|
| `shield` | boolean | Whether to apply or remove shield |
| `no_animation` | boolean | Whether to skip animation and sound |

&nbsp;
Same as the original function, but with an additional option argument `no_animation`; which if set to `true` skips all sound and animation and applies the effect immediately.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetShield(true, true)
```

&nbsp;

## `SetSpaceColor`

- `void` &nbsp; `Pawn:SetSpaceColor(spaceColor)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `spaceColor` | boolean | Whether the unit's occupying tile is colored or not |

&nbsp;
Sets/unsets whether the unit's occupying tile will be colored or not.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetSpaceColor(false)
```

&nbsp;

## `SetTeleporter`

- `void` &nbsp; `Pawn:SetTeleporter(teleporter)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `teleporter` | boolean | Whether to make the pawn a Teleporter, or to remove that ability |

&nbsp;
Changes the pawn's movement type to that of a Teleporter if `teleporter` is `true`, or removes that ability if `false`.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetTeleporter(true)
```

&nbsp;

## `SetUndoLoc`

- `void` &nbsp; `Pawn:SetUndoLoc(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location to move the unit when using Undo Move |

&nbsp;
Changes the unit's undo location to the specified location.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetUndoLoc(Point(0,0))
```

&nbsp;

## `SetWeaponClass`

- `void` &nbsp; `Pawn:SetWeaponClass(weaponIndex, class)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `weaponIndex` | number | The weapon to change |
| `class` | string | The class to set |

&nbsp;
Changes the weapon at the specified index's class.

*Note: The class referred to by this function is the class in the weapon object. This is by default set to be the same as the class of the owning unit. This weapon class is then compared to the class of the weapon type table in lua to see if the weapon should have an increased cost for being off-class.*

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetWeaponClass(1, "Brute")
```

&nbsp;

## `SetWeaponLimitedRemaining`

- `void` &nbsp; `Pawn:SetWeaponLimitedRemaining(weapon_index, remaining)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `weapon_index` | number | The index of the weapon we want to set. Usually 1 or 2 |
| `remaining` | number | The number of remaining uses we want to set for the weapon |

&nbsp;
Changes the remaining limited uses for a weapon to the specified amount.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetWeaponLimitedRemaining(1, 1) 
```

&nbsp;

## `SetWeaponLimitedUses`

- `void` &nbsp; `Pawn:SetWeaponLimitedUses(weapon_index, uses)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `weapon_index` | number | The index of the weapon we want to set. Usually 1 or 2 |
| `uses` | number | The number of total uses we want to set for the weapon |

&nbsp;
Changes the total limited uses for a weapon to the specified amount.

Example:
```lua
local pawn = Board:GetPawn(0) 
pawn:SetWeaponLimitedUses(1, 1) 
```

&nbsp;