This page describes functions of `Board` that have been added or changed as part of memedit.

- For a page about the `Board` class as defined in vanilla version of the game, see [Vanilla Board](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Board)
- For a page about the `Board` class functions added by the mod loader, see [Board](https://github.com/itb-community/ITB-ModLoader/wiki/Board).

&nbsp;

# Table of Contents

* [Board](#Board)
    * [GetAttackOrder](#GetAttackOrder)
    * [GetFireType](#GetFireType)
    * [GetHighlighted](#GetHighlighted)
    * [GetMaxHealth](#GetMaxHealth)
    * [GetPeopleEvacuated](#GetPeopleEvacuated)
    * [GetPeoplePopulated](#GetPeoplePopulated)
    * [GetRubbleType](#GetRubbleType)
    * [GetTerrainIcon](#GetTerrainIcon)
    * [GetUniqueBuilding](#GetUniqueBuilding)
    * [IsForest](#IsForest)
    * [IsForestFire](#IsForestFire)
    * [IsHighlighted](#IsHighlighted)
    * [IsShield](#IsShield)
    * [RemoveItem](#RemoveItem)
    * [SetAcid](#SetAcid)
    * [SetFireType](#SetFireType)
    * [SetFrozen](#SetFrozen)
    * [SetPeopleEvacuated](#SetPeopleEvacuated)
    * [SetPeoplePopulated](#SetPeoplePopulated)
    * [SetRubbleType](#SetRubbleType)
    * [SetShield](#SetShield)
    * [SetUniqueBuilding](#SetUniqueBuilding)

&nbsp;

# Board

&nbsp;

## `GetAttackOrder`

- `number` &nbsp; `Board:GetAttackOrder()`

&nbsp;
After pressing end turn, the game goes through a few phases; fire -> lightning -> etc -> enemy attacks -> enemy spawns. This function returns an integer from 0-6 indicating some of these phases. It can not identify when the enemy carry out attacks or spawn. It will stay at its idle state 6 during that time.

| Constant | Integer | Notes |
|-|-|-|
| ATTACK_ORDER_START | 0 | unknown if this index have any more specific meaning |
| ATTACK_ORDER_FIRE | 1 |
| ATTACK_ORDER_LIGHTNING | 2 |
| ATTACK_ORDER_TENTACLES | 3 |
| ATTACK_ORDER_REGENERATION | 4 |
| ATTACK_ORDER_TECHNICIAN | 5 | unconfirmed, but the best guess so far |
| ATTACK_ORDER_IDLE | 6 | The idle value until next end turn |

Example:
```lua
LOG("Current Attack Order =", Board:GetAttackOrder()) 
```

&nbsp;

## `GetFireType`

- `number` &nbsp; `Board:GetFireType(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

&nbsp;
Returns the integer for the fire type on the specified tile.

| Constant | Integer |
| ------- | ------ |
| FIRE_TYPE_NONE | 0 |
| FIRE_TYPE_NORMAL_FIRE | 1 |
| FIRE_TYPE_FOREST_FIRE | 2 |

&nbsp;

Example:
```lua
local loc = Point(0,0) 
LOGF("Tile %s has fire type %s",
	loc:GetString(),
	Board:GetFireType(loc)
)
```

&nbsp;

## `GetHighlighted`

- `Point` &nbsp; `Board:GetHighlighted()`

&nbsp;
Returns the location of the tile currently being highlighted; or `nil` if no tile is being highlighted.

Example:
```lua
local highlighted = Board:GetHighlighted() 
if highlighted then 
	LOGF("Tile %s is being highlighted", highlighted:GetString()) 
else 
	LOG("No tile is being highlighted") 
end
```

&nbsp;

## `GetMaxHealth`

- `number` &nbsp; `Board:GetMaxHealth(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

&nbsp;
Returns the maximum health of a tile.

Example:
```lua
local loc = Point(0,0) 
LOGF("Tile %s has %s maximum health",
	loc:GetString(),
	Board:GetMaxHealth(loc)
)
```

&nbsp;

## `GetPeopleEvacuated`

- `number` &nbsp; `Board:GetPeopleEvacuated(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

Returns the number of people evacuated from the tile. I.e. If the building was evacuated, the number of people that were in the building.

Evacuated people will still count for the mission score even if the building is destroyed.

This can be called on any tile but is only meaningful on buildings. The game seems to ignore people evacuated values for non-building tiles.

Example:
```lua
local loc = Point(0,0) 
if Board:IsTerrain(loc, TERRAIN_BUILDING) then
	LOGF("Building at %s has %s people evacuated",
		loc:GetString(),
		Board:GetPeopleEvacuated(loc)
	)
end
```

&nbsp;

## `GetPeoplePopulated`

- `number` &nbsp; `Board:GetPeoplePopulated(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

Returns the number of people populating the tile. I.e. The score associated with a building.

This can be called on any tile but is only meaningful on buildings. The game seems to ignore people populated values for non-building tiles.

Example:
```lua
local loc = Point(0,0) 
if Board:IsTerrain(loc, TERRAIN_BUILDING) then
	LOGF("Building at %s has %s people",
		loc:GetString(),
		Board:GetPeoplePopulated(loc)
	)
end
```

&nbsp;

## `GetRubbleType`

- `int` &nbsp; `Board:GetRubbleType(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

&nbsp;
Returns an integer indicating what kind of rubble type a tile has. It can be either mountain rubble or building rubble.

| Constant | Integer |
|----------|---------|
| RUBBLE_MOUNTAIN | 0 |
| RUBBLE_BUILDING | 1 |

Example:
```lua
local loc = Point(0,0) 
LOGF("The rubble type of tile %s is %s", 
	loc:GetString(), 
	Board:GetRubbleType(loc) 
)
```

&nbsp;

## `GetTerrainIcon`

- `string` &nbsp; `Board:GetTerrainIcon(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

&nbsp;
Returns the name of the terrain icon being displayed on a tile, or an empty string if no terrain icon is being displayed. This is the same name specified when setting a terrain icon with `Board.SetTerrainIcon`.

Example:
```lua
local loc = Point(0,0) 
LOGF("Tile %s has terrain icon %s",
	loc:GetString(),
	Board:GetTerrainIcon(loc)
)
```

&nbsp;

## `GetUniqueBuilding`

- `string` &nbsp; `Board:GetUniqueBuilding(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

&nbsp;
Returns the name of the unique building on a board tile. Returns `nil` for tiles with no unique building.

Example:
```lua
local loc = Point(0,0) 
LOGF("Tile %s has unique building %q",
	loc:GetString(),
	tostring(Board:GetUniqueBuilding(loc))
)
```

&nbsp;

## `IsForest`

- `boolean` &nbsp; `Board:IsForest(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if the specified tile is a forest or if it is a forest on fire. `false` otherwise.

Example:
```lua
local loc = Point(0,0) 
LOGF("Tile %s is a forest is %s",
	loc:GetString(),
	Board:IsForest(loc)
)
```

&nbsp;

## `IsForestFire`

- `boolean` &nbsp; `Board:IsForestFire(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if the specified tile is a forest on fire. `false` otherwise.

Example:
```lua
local loc = Point(0,0) 
LOGF("Tile %s is a forest on fire is %s",
	loc:GetString(),
	Board:IsForestFire(loc)
)
```

&nbsp;

## `IsHighlighted`

- `boolean` &nbsp; `Board:IsHighlighted()`

&nbsp;
Returns `true` if any tile on the board is being highlighted, otherwise `false`.

Example:
```lua
LOGF("Board is being highlighted is %s", Board:IsHighlighted())
```

&nbsp;

## `IsShield`

- `boolean` &nbsp; `Board:IsShield(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if the specified tile is shielded. `false` otherwise.

Example:
```lua
local loc = Point(0,0) 
LOGF("Tile %s is shielded is %s",
	loc:GetString(),
	Board:IsShield(loc)
)
```

&nbsp;

## `RemoveItem`

- `void` &nbsp; `Board:RemoveItem(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to remove from |

&nbsp;
Removes the item (usually a mine) from a tile if it has one; otherwise does nothing.

Example:
```lua
local loc = Point(0,0) 
Board:RemoveItem(loc) 
```

&nbsp;

## `SetAcid`

- `void` &nbsp; `Board:SetAcid(loc, acid, no_animation)`
- `void` &nbsp; `Board:SetAcid(loc, acid)`
- [Original function](
https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Board#setacid) moved to `SetAcidVanilla`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to change |
| `acid` | boolean | Whether to set or unset acid on the tile |
| `no_animation` | boolean | Whether to skip sounds and animation or not |

&nbsp;
Applies acid to specified tile if `acid` is `true`, or removed it if `false`.

If `no_animation` is `true`, the tile will become frozen/unfrozen immediately, skipping all animation and sounds normally associated with freeze/unfreeze.

Example:
```lua
local loc = Point(0,0) 
local acid = true 
local no_animation = true 
Board:SetAcid(loc, acid, no_animation)
```

&nbsp;

## `SetFireType`

- `void` &nbsp; `Board:SetFireType(loc, fire_type)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to set |
| `fire_type` | number | The fire type we want to set |

&nbsp;
Sets the fire type of the specified tile. Changing a tile on fire to a forest will not create a forest fire but instead add the forest ontop of the fire. This function allows for proper setting of forest fires over fires

| Constant | Integer |
| ------- | ------ |
| FIRE_TYPE_NONE | 0 |
| FIRE_TYPE_NORMAL_FIRE | 1 |
| FIRE_TYPE_FOREST_FIRE | 2 |

Example:
```lua
local loc = Point(0,0) 
Board:SetFireType(loc, FIRE_TYPE_FOREST_FIRE ) 
```

&nbsp;

## `SetFrozen`

- `void` &nbsp; `Board:SetFrozen(loc, frozen, no_animation)`
- `void` &nbsp; `Board:SetFrozen(loc, frozen)`
- [Original function](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Board#setfrozen) moved to `SetFrozenVanilla`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to change |
| `frozen` | boolean | Whether to freeze or unfreeze the tile |
| `no_animation` | boolean | Whether to skip sounds and animation or not |

&nbsp;
Freezes the specified tile if `frozen` is `true`, or unfreezes it if `false`.

If `no_animation` is `true`, sounds and animations are skipped, and the effect is applied immediately.

Example:
```lua
local loc = Point(0,0) 
local frozen = true 
local no_animation = true 
Board:SetFrozen(loc, frozen, no_animation)
```

&nbsp;

## `SetPeopleEvacuated`

- `void` &nbsp; `Board:SetPeopleEvacuated(loc, evacuated)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to change |
| `evacuated` | integer | Number of people evacuated from the tile |

&nbsp;
Sets the number of people evacuated for the tile. I.e. If the building was evacuated, the number of people that were in the building.

Evacuated people will still count for the mission score even if the building is destroyed.

This can be set on any tile but is only meaningful on buildings. The game seems to ignore people evacuated values for non-building tiles.

Example:
```lua
local loc = Point(0,0) 
if Board:IsTerrain(loc, TERRAIN_BUILDING) then
	Board:GetPeopleEvacuated(loc, 42)
end
```

&nbsp;

## `SetPeoplePopulated`

- `void` &nbsp; `Board:SetPeoplePopulated(loc, evacuated)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to change |
| `population` | integer | Number of people populating the tile |

&nbsp;
Sets the number of people populating the tile. I.e. The score associated with a building.

This can be called on any tile but is only meaningful on buildings. The game seems to ignore people populated values for non-building tiles.

Example:
```lua
local loc = Point(0,0) 
if Board:IsTerrain(loc, TERRAIN_BUILDING) then
	Board:SetPeoplePopulated(loc, 42)
end
```

&nbsp;

## `SetRubbleType`

- `void` &nbsp; `Board:SetRubbleType(loc, rubble_type)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to set |
| `rubble_type` | number | The rubble type we want to set |

&nbsp;
Sets the rubble type of the specified tile. Changing a tile to mountain or building will also change the rubble type of a tile.

| Constant | Integer |
|----------|---------|
| RUBBLE_MOUNTAIN | 0 |
| RUBBLE_BUILDING | 1 |

Example:
```lua
local loc = Point(0,0) 
Board:SetTerrain(loc, TERRAIN_BUILDING) 
Board:SetTerrain(loc, TERRAIN_RUBBLE) 
Board:SetRubbleType(loc, RUBBLE_MOUNTAIN) 
```

&nbsp;

## `SetShield`

- `void` &nbsp; `Board:SetShield(loc, shield, no_animation)`
- `void` &nbsp; `Board:SetShield(loc, shield)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to change |
| `shield` | boolean | Whether to shield or remove shield from the tile |
| `no_animation` | boolean | Whether to skip the shield/unshield animation |

&nbsp;
Shields the specified tile if `shield` is `true`, or unshields it if `false`.

If `no_animation` is `true`, sounds and animations are skipped, and the effect is applied immediately.

Example:
```lua
local loc = Point(0,0) 
local shield = true 
local no_animation = true 
Board:SetShield(loc, shield, no_animation)
```

&nbsp;

## `SetUniqueBuilding`

- `void` &nbsp; `Board:SetUniqueBuilding(loc, structureId)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to change |
| `structureId` | string | The structure id we want to add |

&nbsp;
Sets the unique building on a tile to a specified structure id. If `""`, any current unique building will be removed.

Example:
```lua
local loc = Point(0,0) 
local structureId = "str_bar1" 
Board:SetUniqueBuilding(loc, structureId)
```

&nbsp;
