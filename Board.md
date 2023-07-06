This page describes functions of `Board` that have been added or changed as part of memedit.

- For a page about the `Board` class as defined in vanilla version of the game, see [Vanilla Board](https://github.com/itb-community/ITB-ModLoader/wiki/%5BVanilla%5D-Board)
- For a page about the `Board` class functions added by the mod loader, see [Board](https://github.com/itb-community/ITB-ModLoader/wiki/Board).

&nbsp;

# Table of Contents

* [Board](#Board)
    * [GetFireType](#GetFireType)
    * [GetHighlighted](#GetHighlighted)
    * [GetMaxHealth](#GetMaxHealth)
    * [GetTerrainIcon](#GetTerrainIcon)
    * [GetUniqueBuilding](#GetUniqueBuilding)
    * [IsForest](#IsForest)
    * [IsForestFire](#IsForestFire)
    * [IsHighlighted](#IsHighlighted)
    * [IsShield](#IsShield)
    * [SetAcid](#SetAcid)
    * [SetFrozen](#SetFrozen)
    * [SetShield](#SetShield)
    * [SetUniqueBuilding](#SetUniqueBuilding)

&nbsp;

# Board

&nbsp;

## `GetFireType`

- `number` &nbsp; `Board:GetFireType(loc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | The location of the board tile we want to check |

&nbsp;
Returns the integer for the fire type on the specified tile.

| Terrain | Health |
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
