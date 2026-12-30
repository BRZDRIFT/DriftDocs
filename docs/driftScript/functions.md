## gx_get_bg_shader_val
```sq
float gx_get_bg_shader_val(int index)
```


## gx_get_bg_shader_val
```sq
float gx_get_bg_shader_val(int index)
```

- index must be between `[0-15]`
- get float value that is being used by the background gpu shader
## gx_set_bg_shader_val
```sq
void gx_set_bg_shader_val(int index, float val)
```

- index must be between `[0-15]`
- set float value that can be used by the background gpu shader
## gx_sim_ticks_to_seconds
```sq
float gx_sim_ticks_to_seconds(int ticks)
```

- converts simTicks to seconds
- equivalent to: `(simTicks / 20.0)`
- note: simulation runs every 50ms (20 times/second)
## gx_seconds_to_sim_ticks
```sq
int gx_seconds_to_sim_ticks(float seconds)
```

- converts `seconds` to `simTicks`
- equivalent to: `(seconds * 20).tointeger()`
- note: simulation runs every 50ms (20 times/second)
## gx_get_seconds
```sq
float gx_get_seconds()
```

- return game time in seconds
- equivalent to: `gx_sim_ticks_to_seconds(gx_get_sim_tick())`
## gx_str_encode_color_id
```sq
string gx_str_encode_color_id(int colorID)
```


## gx_str_encode_color
```sq
string gx_str_encode_color(Float3 color)
```


## gx_str_encode_complex_color
```sq
string gx_str_encode_complex_color(ComplexColor color)
```


## gx_str_encode_color_hex3
```sq
string gx_str_encode_color_hex3(int hex)
```


## gx_get_sim_tick
```sq
int gx_get_sim_tick()
```

- Returns the current sim tick number in simulation.
- The `gx_sim_init()` call will have `tick = 0`
- The first `gx_sim_update()` call will have `tick = 1`
- The second `gx_sim_update()` call will have `tick = 2`, etc..
- every tick corresponds to 50ms real time
## gx_create_unit
```sq
int gx_create_unit(table params)
```

```sq
table params = {
    string m_ud,  # required
    int m_playerID,     # required
    Float2 m_pos,
    string m_location,
    int m_level,
    bool m_bForceGhostMode,
    bool m_bSieged,
    bool m_bLiftedStructure,
    bool m_bBurrowed
}
```

- Will create unit of type `m_ud` at position `m_pos` or at location `m_location` for player `m_playerID`.
- It is undefined behavior to have both `m_pos` and `m_location` set.
- If neither `m_pos` nor `m_location` is set, unit will be created at `(0, 0)`
- Units may not be placed at the exact center of `m_location`, if you need exact position use `m_pos`.
- Setting `m_bForceGhostMode` is shortcut so u don't need to set `set_unit_prop(UnitProp.ForceGhostMode, ..)` after unit creation.
## gx_create_units
```sq
int[] gx_create_units(table params)
```

```sq
table params = {
    ... same as gx_create_unit ...
    int m_count = 0         # num units to create
}
```

- Same as `gx_create_unit` except accepts a `m_count` parameter, and return an array of unit ids
## gx_get_distance_between_units
```sq
float gx_get_distance_between_units(int unit0, int unit1)
```

- returns the distance between the edges of two units
- will return 0 if one or both of the units do not exist
## gx_get_nearby_units
```sq
int[] gx_get_nearby_units(table params = {})
```

```sq
table params = {
    int m_unitID,                           # unit_id to center search on
    float m_radius,                         # search radius around unit
    string m_tags[],                        # Optional, Filter for unit tags
    int m_playerIDs[],                      # Optional, Filter for player_id
    int m_forceIDs[],                       # Optional, Filter for force_id
    string m_uds[],                         # Optional, Filter for certain unit types
    string m_exceptUds[],                   # Optional, ignore certain unit types
    string m_vars[],                        # Optional, Filter for UnitVariables (gx_set_unit_var)
    string m_exceptVars[],                  # Optional, ignore if unit var is set
    bool m_bIncludeAirUnits = true,         # Optional, Set to false if you want to exclude air units
    bool m_bIncludeGroundUnits = true,      # Optional, set to false if you want to exclude ground units
    bool m_bIncludeCompletedUnits = true,   # Optional, include units fully constructed
    bool m_bIncludeNotCompletedUnits = false # Optional, include units not yet fully constructed
    bool m_bIncludeKilledUnits = false,     # Optional, Set to true if you want to include killed units
    bool m_bIncludeRemovedUnits = false,    # Optional, set to true if you want to include removed units
    bool m_bIncludeProjectiles = false      # Optional, include projectiles (default: false)
}
```

- `m_unitID` required to be set
- `m_radius` required to be set
- returns units whos outer edges have a distance equal/less than `m_radius` from `m_unitID`.
- `note:` `m_unitID` will be included in part of query result
## gx_get_nearby_units_count
```sq
int gx_get_nearby_units_count(table params = {})
```

```sq
table params = {
    int m_unitID,                           # unit_id to center search on
    float m_radius,                         # search radius around unit
    string m_tags[],                        # Optional, Filter for unit tags
    int m_playerIDs[],                      # Optional, Filter for player_id
    int m_forceIDs[],                       # Optional, Filter for force_id
    string m_uds[],                         # Optional, Filter for certain unit types
    string m_exceptUds[],                   # Optional, ignore certain unit types
    string m_vars[],                        # Optional, Filter for UnitVariables (gx_set_unit_var)
    string m_exceptVars[],                  # Optional, ignore if unit var is set
    bool m_bIncludeAirUnits = true,         # Optional, Set to false if you want to exclude air units
    bool m_bIncludeGroundUnits = true,      # Optional, set to false if you want to exclude ground units
    bool m_bIncludeCompletedUnits = true,   # Optional, include units fully constructed
    bool m_bIncludeNotCompletedUnits = false # Optional, include units not yet fully constructed
    bool m_bIncludeKilledUnits = false,     # Optional, Set to true if you want to include killed units
    bool m_bIncludeRemovedUnits = false,    # Optional, set to true if you want to include removed units
    bool m_bIncludeProjectiles = false      # Optional, include projectiles (default: false)
}
```

- `m_unitID` required to be set
- `m_radius` required to be set
- returns units whos outer edges have a distance equal/less than `m_radius` from `m_unitID`.
- `note:` `m_unitID` will be included in part of query result
## gx_get_units
```sq
int[] gx_get_units(table params = {})
```

```sq
table params = {
    string m_locations[],                   # Optional
    string m_aabrs[],                       # Optional
    BoundsCheck m_boundsCheck               # Default: BoundsCheck.Center
    string m_tags[],                        # Optional, Filter for unit tags
    int m_playerIDs[],                      # Optional, Filter for player_id
    int m_forceIDs[],                       # Optional, Filter for force_id
    string m_uds[],                         # Optional, Filter for certain unit types
    string m_exceptUds[],                   # Optional, ignore certain unit types
    string m_vars[],                        # Optional, Filter for UnitVariables (gx_set_unit_var)
    string m_exceptVars[],                  # Optional, ignore if unit var is set
    bool m_bIncludeAirUnits = true,         # Optional, Set to false if you want to exclude air units
    bool m_bIncludeGroundUnits = true,      # Optional, set to false if you want to exclude ground units
    bool m_bIncludeCompletedUnits = true,   # Optional, include units fully constructed
    bool m_bIncludeNotCompletedUnits = false # Optional, include units not yet fully constructed
    bool m_bIncludeKilledUnits = false,     # Optional, Set to true if you want to include killed units
    bool m_bIncludeRemovedUnits = false,    # Optional, set to true if you want to include removed units
    bool m_bIncludeProjectiles = false      # Optional, include projectiles (default: false)
}
```

- If `m_locations` is defined:
    - Searches at `m_locations` for units
- If `m_aabrs` is defined:
    - Searches at `m_aabrs` for units
- If `m_locations` and `m_aabrs` is not defined:
    - Searches for units on entire map
## gx_get_units_count
```sq
int gx_get_units_count(table params = {})
```

```sq
table params = {
    string m_locations[],                   # Optional
    string m_aabrs[],                       # Optional
    BoundsCheck m_boundsCheck               # Default: BoundsCheck.Center
    string m_tags[],                        # Optional, Filter for unit tags
    int m_playerIDs[],                      # Optional, Filter for player_id
    int m_forceIDs[],                       # Optional, Filter for force_id
    string m_uds[],                         # Optional, Filter for certain unit types
    string m_exceptUds[],                   # Optional, ignore certain unit types
    string m_vars[],                        # Optional, Filter for UnitVariables (gx_set_unit_var)
    string m_exceptVars[],                  # Optional, ignore if unit var is set
    bool m_bIncludeAirUnits = true,         # Optional, Set to false if you want to exclude air units
    bool m_bIncludeGroundUnits = true,      # Optional, set to false if you want to exclude ground units
    bool m_bIncludeCompletedUnits = true,   # Optional, include units fully constructed
    bool m_bIncludeNotCompletedUnits = false # Optional, include units not yet fully constructed
    bool m_bIncludeKilledUnits = false,     # Optional, Set to true if you want to include killed units
    bool m_bIncludeRemovedUnits = false,    # Optional, set to true if you want to include removed units
    bool m_bIncludeProjectiles = false      # Optional, include projectiles (default: false)
}
```

- If `m_locations` is defined:
    - Searches at `m_locations` for units
- If `m_aabrs` is defined:
    - Searches at `m_aabrs` for units
- If `m_locations` and `m_aabrs` is not defined:
    - Searches for units on entire map
## gx_units_touching
```sq
int[] gx_units_touching(int u0, int u1)
```

- Returns `true` if the two units are "touching" (nearby eachother)
## gx_create_explosion
```sq
void gx_create_explosion(table params)
```

```sq
table params = {
    float m_size,
    float m_hue,
    float m_hueShift,
    float m_brightness,
    ExplosionType m_type,
    bool m_bRadial,
    string m_location,
    bool m_bPlaySound,
    string m_sound,
    string m_soundPack,
}
```

- Only one `m_sound` or `m_soundPack` should be set
- If neither `m_sound` nor `m_soundPack` is set, default sound will be played.

Example:
```sq
gx_create_explosion( {
    m_location = "my_location"
} )
```

## gx_kill_unit
```sq
void gx_kill_unit(int unitID)
```

- kills the unit `unit_id`.
- It is safe to call this function on already killed units
## gx_unit_exists
```sq
bool gx_unit_exists(int unitID)
```

- checks if unit still exists in the game
## gx_remove_unit
```sq
bool gx_remove_unit(int unitID)
```

- marks the unit to be removed by game
- `unit_id` will be removed from game before the next `gx_sim_update` call
- It is safe to call this function on already killed or removed units
## gx_is_unit_alive_and_constructed
```sq
bool gx_is_unit_alive_and_constructed(int unitID)
```

- returns `true` if unit is alive and constructed
- returns `false` if unit_id is invalid or unit no longer exists in game
## gx_is_unit_alive
```sq
bool gx_is_unit_alive(int unitID)
```

- returns `true` if unit is alive
- returns `false` if unit_id is invalid or unit no longer exists in game
- Note: This function still returns `true` if unit is not yet fully constructed
- equivalent to calling `!gx_is_unit_killed(unit_id)`
## gx_is_unit_killed
```sq
bool gx_is_unit_killed(int unitID)
```

- returns `true` if the unit `unit_id` is killed
- returns `true` if unit does not exist
- equivalent to calling `!gx_is_unit_alive(unit_id)`
## gx_get_unit_position
```sq
Float3 gx_get_unit_position(int unitID)
```

- returns position of unit
- returns `Float3(0.0, 0.0, 0.0)` if unit no longer exists
## gx_is_ground_unit
```sq
bool gx_is_ground_unit(int unitID)
```

- returns if unit is currently a `ground` unit
- units are always in either the `ground` or `air` state
- note: knock-back effect can cause `ground` units to temporarily become `air` units
- equivalent to calling `!gx_is_air_unit(unit_id)`
## gx_is_air_unit
```sq
bool gx_is_air_unit(int unitID)
```

- returns if unit is currently an `air` unit
- units are always in either the `ground` or `air` state
- note: knock-back effect can cause `ground` units to temporarily become `air` units
- equivalent to calling `!gx_is_ground_unit(unit_id)`
## gx_get_player
```sq
int gx_get_player(int unitID)
```

- returns the `player_id` for unit `unit_id`
- if unit does not exist, will return 0
## gx_set_achievement_for_player
```sq
void gx_set_achievement_for_player(int playerID, string achievementID)
```

- This function only works for 'official' maps.
- Calling this function on a non-official user map will result in a no-op.
## gx_get_players
```sq
int[] gx_get_players(table params = {})
```

```sq
table params = {
    int m_forceIDs[],
    int m_playerIDs[],
    VictoryStatus m_allowedVictoryStates[],
    bool m_bIncludeNormalPlayers = true,
    bool m_bIncludeNeutralPlayer = false,
    bool m_bIncludeRescuePlayer = false,
    bool m_bIncludeHostilePlayer = false,
    bool m_bPlayerMustBeInGame = false
}
```

- Function is used to query and/or filter playerIDs based on simple coonditions
- If neither m_forceIDs[] nor m_playerIDs[] is set, then will consider all players
- If `m_allowedVictoryStates` is not set, any victory state will be considered
- It is valid to have both `m_forceIDs` and `m_playerIDs` set -- the players from `m_forceIDs` and `m_playerIDs` will be merged.
## gx_fling_unit
```sq
void gx_fling_unit(int unitID, table params = {})
```

```sq
table params = {
    Float3 m_dir2d,
    Float3 m_dir3d,
    float m_force,
    bool m_bFlingLookAtDir = false,
    bool m_bFlingStructures = false
}
```

- If neither `m_dir2d` nor `m_dir3d` is set, unit will be thrown in random direction
- Only `m_dir2d` or `m_dir3d` should be set. Setting both is undefined behavior.
## gx_set_on_victory_props
```sq
void gx_set_on_victory_props(VictoryStatus type, int playerIDs([]), table params)
```

```sq
table params = {
    string m_img,
    float m_imgSpeedFactor,
    string m_sound,
    float m_volume = 1,
    float m_pitch = 1,
    ComplexColor m_color,
    ComplexColor m_bgColor
}
```

## gx_set_victory_status
```sq
void gx_set_victory_status(table params)
```

```sq
table params = {
    int m_status = VictoryStatus.Victory,   # Valid options:
                                            # VictoryStatus.Victory or VictoryStatus.Defeat
                                            # Default: VictoryStatus.Victory
    int m_playerIDs[],
    int m_forceIDs[],
    bool m_bAllPlayers = false,
    bool m_bAllForces = false,
    bool m_bKillAllUnits            # Optional
                                    # if (m_status == VictoryStatus.Victory)
                                    #      default: false
                                    # if (m_status == VictoryStatus.Defeat)
                                    #      default: true
}
```

## gx_melee_trigger
```sq
int gx_melee_trigger(table params)
```

```sq
table params = {
    int m_playerID,
    int m_townHallID,
    int m_numWorkersToCreate,   # optional, will set to default
    int m_gemstones,            # optional, will set to default
    int m_fungus                # optional, will set to default
}
```

- Will create workers for `m_townHallID` and begin automining for all nearby workers to nearby gemstones.
- One of `m_playerID` or `m_townHallID` must be set. If both are set, the townhall's player_id will be used.
- if `m_townHallID` is unset or 0, a townhall will automatically be created for player `m_playerID` at their starting location.
- All nearby workers to townhall will begin automining nearby minerals
- Usually you should call this in `gx_sim_init` function
- Function will also auto-start building a worker for player
- returns `unit_id` of townhall (either the one created, or the one passed in)
- will return `0` on error
## gx_melee_has_structures
```sq
bool gx_melee_has_structures(int playerID)
```

- returns true if player has at least one structure
- same condition used in 1v1 games for defeat condition
## gx_print
```sq
void gx_print(string msg, table params = {})
```

```sq
table params = {
    int m_forceIDs[],
    int m_playerIDs[],
    bool m_bPlaySound,
    string m_sound,
    string m_soundPack
}
```

- If both m_forceIDs and m_playerIDs are undefined, message will be sent to all players
## gx_is_unit_removed
```sq
bool gx_is_unit_removed(int unitID)
```

- returns if unit is marked to be removed
- will still return `true` if unit_id does not exist
## gx_set_unit_position
```sq
void gx_set_unit_position(int unitID, table params)
```

```sq
table params = {
    string m_location,      # location to put unit
}
```

Example:
```sq
gx_set_unit_position(some_unit, { m_location = "location_to_teleport_to" } )
```

- it is undefined to not set `m_location`
- if `m_location` does not exist, unit will be teleported to Float2(0.0, 0.0)
## gx_set_terrain_type
```sq
void gx_set_terrain_type(table params = {})
```

```sq
table params = {
    TerrainType m_type          # Required. The type of terrain to change to. See TerrainType enum.
    int m_secondary = 0         # Secondary terrain type. (default = 0)
    Int2 m_index,               # 2d index of square to change terrain type of
    int m_index2,               # 0 or 1, 0 indicates bottom triangle, 1 indicates top.
                                # If index2 is not defined, entire square specified by m_index
                                # will be set to terrain type (i.e. both triangles, top and bottom).
                                # m_index and index2 are ignored if m_location is set.
    string m_location,          # location to set terrain tile types.,
    string m_triangleGroup      # triangle group to set terrian tile stype
}
```


Example that sets terrain at location `my_location` to Pacifist type:
```sq
gx_set_terrain_type({
    m_type = TerrainType.Normal,
    m_secondary = SecondaryTerrainTypeNormal.Pacifist,
    m_location = "my_location"
})
```

## gx_set_terrain_type_2
```sq
void gx_set_terrain_type_2(table params = {})
```

```sq
table params = {
    TerrainType m_type              # Required. The type of terrain to change to. See TerrainType enum.
    int m_secondary = 0             # Secondary terrain type. (default = 0)
    string m_locations[],           # location to set terrain tile types.,
    AABR m_aabrs[],                 # aabrs to set terrain tile type
    string m_excludeLocations[],    # location to NOT set terrain tile types.,
    AABR m_excludeAABRs[]           # aabrs to NOT set terrian tile stype
}
```

## gx_set_terrain_type_3
```sq
void gx_set_terrain_type_3(table params = {})
```

```sq
table params = {
    float m_radius,
    Float2 m_center,
    TerrainType m_type,
    int m_secondary,
    int m_triGroups[]
}
```

- Set the triangle types overlapping region defined by `m_radius` and `m_center` to `m_type`/`m_secondary` if they belong to any of the tri groups specified in `m_triGroups`
- This function should be used if you are using barrels for 'destroying' terrain and making them space, or other terrain..
```sq
table params = {
    TerrainType m_type              # Required. The type of terrain to change to. See TerrainType enum.
    int m_secondary = 0             # Secondary terrain type. (default = 0)
    string m_locations[],           # location to set terrain tile types.,
    AABR m_aabrs[],                 # aabrs to set terrain tile type
    string m_excludeLocations[],    # location to NOT set terrain tile types.,
    AABR m_excludeAABRs[]           # aabrs to NOT set terrian tile stype
}
```

## gx_get_terrain_type
```sq
Int2 gx_get_terrain_type(int index, int index2 = 0)
```

- returns primary terrain type in `vec.m_x` and returns secondary terrain type in `vec.m_y`
## gx_get_area_vision
```sq
bool gx_get_area_vision(int playerID, table params)
```

```sq
table params = {
    string m_location,
    string m_triangleGroup,
    bool m_bFullMapVision
}
```

- Only one of `m_location`, `m_triangleGroup`, `m_bFullMapVision` should be set
- The only valid valid for `m_bFullMapVision` is `true`
- returns `true` if vision is given for `playerID` at `m_location`, `m_triangleGroup`, or entire map
## gx_set_area_vision
```sq
void gx_set_area_vision(int playerID, table params)
```

```sq
table params = {
    string m_location,
    string m_triangleGroup,
    bool m_bFullMapVision,
    bool m_bSet
}
```

- Only one of `m_location`, `m_triangleGroup`, `m_bFullMapVision` should be set
- The only valid valid for `m_bFullMapVision` is `true`
- `m_bSet` sets whether vision should be given to player at `m_location`, `m_triangleGroup`, or entire map
- The vision at the region lasts forever until `gx_set_area_vision` is called again with `m_bSet = false`

Examples:
```sq
# Gives vision of location `MyLocation` to `somePlayerID`
gx_set_area_vision(somePlayerID, {
    m_location = "MyLocation",
    m_bSet = true
})

# Gives vision of entire map to `somePlayerID`
gx_set_area_vision(somePlayerID, {
    m_bFullMapVision = true,
    m_bSet = true
})

# Removes vision of entire map from `somePlayerID`
gx_set_area_vision(somePlayerID, {
    m_bFullMapVision = true,
    m_bSet = false
})
```

## gx_set_player_camera_look_at
```sq
void gx_set_player_camera_look_at(int playerID, table params)
```

```sq
table params = {
    int m_unitID,
    string m_location
}
```


- Moves camera of `player_id` to look at `m_unit` or `m_location`
- One of `m_unit` or `m_location` should be set. Not both.
## gx_lock_player_camera
```sq
void gx_lock_player_camera(int playerID, table params = {})
```

```sq
table params = {
    int m_unitID,
    string m_location
}
```

- locks `player_id` camera to look at `m_unitID` or `m_location`.
- camera will follow `m_unitID` or `m_location` until `m_unitID` is removed from game
- can unlock camera by calling `gx_unlock_player_camera(player_id)`
- passing empty args for `params` will unlock the camera for `player_id`.
## gx_unlock_player_camera
```sq
void gx_unlock_player_camera(int playerID)
```

- unlocks `player_id` camera position set by `gx_lock_player_camera`
- equivalent to calling `gx_lock_player_camera(player_id, {})`
## gx_set_player_research_level
```sq
void gx_set_player_research_level(int playerID, string researchName, int researchLevel)
```


## gx_get_player_research_level
```sq
int gx_get_player_research_level(int playerID, string researchName)
```


## gx_set_unit_research_level
```sq
void gx_set_unit_research_level(int unitID, string researchName, int researchLevel)
```


## gx_get_unit_research_level
```sq
int gx_get_unit_research_level(int unitID, string researchName)
```


## gx_label3d_create
```sq
int gx_label3d_create(table params)
```

```sq
table params = {
    float m_fontSize,           # default: 20
    string m_text,
    Float2 m_pos,
    string m_location,
    int m_forceIDs[],
    int m_playerIDs[],
    bool m_bRequireVision,      # default: false
	TextHorzAlign m_textHorzAlign,                  # default: TextHorzAlign.Middle
	TextHorzExpandDirection m_horzExpandDirection,  # default: TextHorzExpandDirection.Both
	TextVertExpandDirection m_vertExpandDirection   # default: TextVertExpandDirection.Both

```

- Only one `m_pos` or `m_location` should be set
- `m_fontSize` does not correspond to real font size.
- Zooming in/out in-game will increase/decrease font size accordingly.
- If both `m_forceIDs` and `m_playerIDs` are unset, label is visible to everyone
## gx_label3d_modify
```sq
void gx_label3d_modify(int labelID, table params)
```

```sq
table params = {
    float m_fontSize,
    string m_text,
    Float2 m_pos,
    string m_location,
    int m_forceIDs[],
    int m_playerIDs[],
    bool m_bRequireVision,
	TextHorzAlign m_textHorzAlign,
	TextHorzExpandDirection m_horzExpandDirection,
	TextVertExpandDirection m_vertExpandDirection
```

- Only one `m_pos` or `m_location` should be set
- `m_fontSize` does not correspond to real font size.
- Zooming in/out in-game will increase/decrease font size accordingly.
- If both `m_forceIDs` and `m_playerIDs` are unset, label is visible to everyone
## gx_label3d_destroy
```sq
void gx_label3d_destroy(int labelID)
```


## gx_get_kills
```sq
int gx_get_kills(int playerID, table params = {})
```

```sq
table params = {
    bool m_bAlliedKills,        # default: false
    bool m_bSelfKills,          # default: false
    bool m_bNonAlliedKills,     # default: false
    int m_playerID              # default: false
```

- `m_bAlliedKills`: include allied kills in kill count
- `m_bSelfKills`: include self kills in kill count
- `m_bNonAlliedKills`: include non-allied kills in kill count
- `m_playerID`: include kills of `m_playerID`'s units
- Only one of `m_bAlliedKills`, `m_bSelfKills`, `m_bNonAlliedKills`, `m_playerID` should be set to `true`
## gx_set_objective_status
```sq
void gx_set_objective_status(table params)
```

```sq
table params = {
    string m_name,                                          # required
    ObjectiveStatus m_status = ObjectiveStatus.Complete,    # required, default Complete
    int m_forceIDs[],
    int m_playerIDs[]
```

## gx_add_objective
```sq
void gx_add_objective(table params)
```

```sq
table params = {
    string m_name,          # required
    string m_category,      # required, category to add objective to
    string m_desc,          # description
    int m_forceIDs[],
    int m_playerIDs[]
```

## gx_add_objective_category
```sq
void gx_add_objective_category(table params)
```

```sq
table params = {
    string m_name,          # required, category name
    string m_desc,          # category description
    int m_forceIDs[],
    int m_playerIDs[]
```

## gx_map_init_set_unit_research_num_levels
```sq
void gx_map_init_set_unit_research_num_levels(string research, int numLevels)
```


## gx_map_init_set_player_research_num_levels
```sq
void gx_map_init_set_player_research_num_levels(string research, int numLevels)
```


## gx_map_init_modify_player_research_props
```sq
void gx_map_init_modify_player_research_props(table params)
```

```sq
table params = {
    string m_research,      # required
    int m_level,            # required, default 1
    string m_friendlyName,
    string m_description,
    int m_gemstones,
    int m_fungus,
    int m_supply,
    int m_time,
    Expr<bool> m_req,
    int m_gemstoneIncreasePerLevel,
    int m_fungusIncreasePerLevel,
    int m_timeIncreasePerLevel,
    string m_onFinishedCallbackName
}
```

## gx_map_init_modify_unit_research_props
```sq
void gx_map_init_modify_unit_research_props(table params)
```

```sq
table params = {
    string m_research,      # required
    int m_level,            # required, default 1
    string m_friendlyName,
    string m_description,
    int m_gemstones,
    int m_fungus,
    int m_supply,
    int m_time,
    Expr<bool> m_req,
    int m_gemstoneIncreasePerLevel,
    int m_fungusIncreasePerLevel,
    int m_timeIncreasePerLevel,
    string m_onFinishedCallbackName
}
```

## gx_map_init_modify_player_research_props
```sq
void gx_map_init_modify_player_research_props(table params)
```

```sq
table params = {
    string m_research,      # required
    int m_level,            # required, default 1
    string m_friendlyName,
    string m_description,
    int m_gemstones,
    int m_fungus,
    int m_supply,
    int m_time,
    Expr<bool> m_req,
    int m_gemstoneIncreasePerLevel,
    int m_fungusIncreasePerLevel,
    int m_timeIncreasePerLevel
}
```

## gx_map_init_modify_ud_props
```sq
void gx_map_init_modify_ud_props(string unitName, table params)
```

```sq
table params = {
    string m_friendlyName,
    string m_description,
    string m_portrait,
    bool m_bColoredPortrait,
    HatType m_hat,
    ShoeType m_shoes,
    bool m_bFootprints,
    bool m_bChangePlayerOnTouch,
    int m_size,
    int m_timeToLive,   # set to -1 to live forever (time in ticks)
    InputCode m_buildKey,
    Expr<int> m_gemstoneCost,
    Expr<int> m_fungusCost,
    Expr<int> m_buildTime,
    int m_supplyCost,
    bool m_bDriftMode,
    FogOfWarBlockerType m_fowBlockerType,
    Expr<bool> m_req,
    bool m_bHasHealth,
    int m_maxHealth,
    Expr<int> m_healthLevel,
    int m_healthPerLevel,
    float m_maxSpeed,
    Expr<int> m_speedLevel,
    float m_speedPerLevel,
    int m_baseArmor,
    ArmorType m_armorType,
    Expr<int> m_armorLevel,
    int m_armorPerLevel,
    Expr<int> m_armorExtraLevel,
    int m_armorExtraPerLevel,
    float m_vision,
    Expr<int> m_visionLevel,
    int m_visionPerLevel,
    float m_healthRegen,
    float m_healthRegenPerLevel,
    Expr<int> m_healthRegenLevel,
    int m_maxPlayerCanHave,
    string m_spells[],
    BuildItemTable m_buildItems[],
    string m_onBuildItemCompleteCallbackName,
    BuildStructureItemTable m_buildStructuresBasic[],
    BuildStructureItemTable m_buildStructuresAdv[],
    AutoAttackTable m_autoAttacks[],
    table<string, int> m_startingAmmo,
    int m_fungusHarvestAmount,
    int m_gemstoneHarvestAmount,
    bool m_bDisableHarvest,
    bool m_bDisableTransport,
    bool m_bDisableMove,
    bool m_bEnableCanRepair,
    bool m_bStructureUnit,
    bool m_bAirUnit,
    bool m_bFish,
    bool m_bCritterFlag,
    bool m_bCanBeCarriedByProbe,
    Expr<bool> m_canRideJeepReq,
    int m_sizeInJeep,
    int m_sizeInTransport,
    int m_sizeInBunker,
    Expr<bool> m_ghostMode,
    Expr<bool> m_waterImmunity,
    Expr<bool> m_lavaImmunity,
    Expr<bool> m_terrainImmunity,
    AuraTable m_aura,
    float m_barrelExplodeDamage,
    float m_barrelExplodeRadius,
    float m_barrelExplodeThrowForce
}
```

```sq
BuildItemTable = {
    BuildItemType m_type,
    string m_name,
    Int2 m_pos
}

BuildStructureItemTable = {
    string m_name,
    Int2 m_pos
}

AutoAttackTable {
    float m_range,
    int m_animDuration,
    int m_cooldown,
    bool m_bMelee,
    bool m_bCanTargetAir,
    bool m_bCanTargetGround,
    string m_anim,
    Expr<bool> m_req,
    Expr<int> m_rangeLevel,
    float m_rangePerLevel,
    Expr<int> m_attackLevel,
    AttackTable m_attacks[]
}

AttackTable {
    AttackType m_type,
    bool m_bSplashDamage,
    float m_splashRadius,
    int m_dmg,
    DamageExtraTable m_dmgExtra
}

DamageExtraTable {
    int m_vsLight,
    int m_vsMedium,
    int m_vsHeavy
}

AuraTable {
    float m_radiusMultiplier = 4,
    bool m_bAttackSpeedIncrease = false,
    bool m_bSpeedIncrease = false,
    bool m_bHitReduce = false
}
```

- Feel free to request `BRZDRIFT` to add more modifiable properties
- Setting either `m_fungusHarvestAmount` or `m_gemstoneHarvestAmount` will enable harvesting (unless `m_bDisableHarvest` is `true`)
    - Note: Allowing harvesting will change attack priority and few other things
- parameters in `params` can be assigned `null` to revert to original
## gx_map_init_copy_ud
```sq
string gx_map_init_copy_ud(string name, string newName)
```

- returns `newName` on success, returns empty string on failure
- `newName` must begin with `User_`
- `newName` must not already be a unit data
- `name` must be an existing unit data
## gx_override_ud_props
```sq
void gx_override_ud_props(string ud, int playerID, table params)
```

```sq
table params = {
    string m_friendlyName,
    HatType m_hat,
    ShoeType m_shoes,
    int m_buildTime,
    int m_gemstoneCost,
    int m_fungusCost
}
```

- This function can only be called in `gx_sim_init` and `gx_sim_update` stages
- This function is a no-op if called during `gx_map_init` stage
- All of the values in params can be assigned `null` to revert
- Setting `playerID` to `0` will apply overrides to all players
## gx_ud_exists
```sq
bool gx_ud_exists(string ud)
```

- Checks if the unit data `ud` exists
## gx_modify_scoreboard
```sq
void gx_modify_scoreboard(table params = {})
```

```sq
table params = {
    bool m_bDisplay,
    bool m_bShowForceScores,
    bool m_bShowPlayerScores
}
```

## gx_set_speech_bubble
```sq
int gx_set_speech_bubble(int unit_id, table params = {})
```

```sq
table params = {
    string m_text,          # Speech Bubble text to display
    int m_duration = 60     # duration to display in ticks
                            # set to -1 to make it last forever
                            # default: 60 ticks (3 seconds)
}
```

- set a speech bubble for unit_id
- returns an integer id for the speech bubble
## gx_remove_speech_bubble
```sq
void gx_remove_speech_bubble(int unit_id, int speechBubbleID)
```

- setting `speechBubbleID` to `0` will remove current speech bubble
- Remove speech bubble for unit if current speech bubble ID matches `speechBubbleID`
## gx_remove_current_speech_bubble
```sq
void gx_remove_current_speech_bubble(int unit_id)
```

- Equivalent to calling `gx_remove_speech_bubble(unit_id, 0)`
- Remove speech bubble for unit
## gx_get_sim_var
```sq
mixed gx_get_sim_var(string varName)
```


## gx_set_sim_var
```sq
void gx_set_sim_var(string varName, mixed varValue)
```


## gx_add_sim_var
```sq
void gx_add_sim_var(string varName, mixed varValue)
```


## gx_get_force_var
```sq
mixed gx_get_force_var(int force_id, string varName)
```


## gx_set_force_var
```sq
void gx_set_force_var(int force_id, string varName, mixed varValue)
```


## gx_add_force_var
```sq
void gx_add_force_var(int force_id, string varName, mixed varValue)
```


## gx_get_player_var
```sq
mixed gx_get_player_var(int player_id, string varName)
```


## gx_set_player_var
```sq
void gx_set_player_var(int player_id, string varName, mixed varValue)
```


## gx_add_player_var
```sq
void gx_add_player_var(int player_id, string varName, mixed varValue)
```


## gx_get_unit_var
```sq
mixed gx_get_unit_var(int unit_id, string varName)
```


## gx_set_unit_var
```sq
void gx_set_unit_var(int unit_id, string varName, mixed varValue)
```


## gx_add_unit_var
```sq
void gx_add_unit_var(int unit_id, string varName, mixed varValue)
```


## gx_delete_unit_var
```sq
void gx_delete_unit_var(int unitID, string varName)
```


## gx_has_unit_var
```sq
bool gx_has_unit_var(int unitID, string varName)
```


## gx_set_unit_ammo
```sq
void gx_set_unit_ammo(int unit_id, string ammoName, int count)
```


## gx_get_unit_ammo
```sq
int gx_get_unit_ammo(int unit_id, string ammoName)
```


## gx_add_unit_ammo
```sq
void gx_add_unit_ammo(int unit_id, string ammoName, int count)
```


## gx_set_player_ammo_in_unit
```sq
void gx_set_player_ammo_in_unit(int unit_id, string ammoName, int count)
```


## gx_get_player_ammo_in_unit
```sq
int gx_get_player_ammo_in_unit(int unit_id, string ammoName)
```


## gx_add_player_ammo_in_unit
```sq
void gx_add_player_ammo_in_unit(int unit_id, string ammoName, int count)
```


## gx_get_player_ammo_total
```sq
int gx_get_player_ammo_total(int player_id, string ammoName)
```

```sq
table params = {
    string m_tag,           # Required                                 (string)
    int m_player_id = 0     # Optional, used to Filter. Default = 0.   (int)
}
```

- Returns how much `player ammo` of type `ammoName` the player has
- returns unit_id with the given `m_name` or
- unit name can be set in map editor.
- if multiple units have the same name, the first will be returned.
## gx_kill_all_units
```sq
void gx_kill_all_units(table params = {})
```

```sq
table params = {
    int m_playerIDs[],  # Optional
    int m_forceIDs[],   # Optional
}
```

## gx_is_players_mutually_allied
```sq
bool gx_is_players_mutually_allied(table params)
```

```sq
table params = {
    int m_forceIDs[],
    int m_playerIDs[],
    bool m_bCheckAlliedVictory = true
}
```

## gx_is_player_allied_to
```sq
bool gx_is_player_allied_to(int playerID, int otherPlayerID)
```


## gx_set_player_allied_to
```sq
void gx_set_player_allied_to(int playerID, int otherPlayerID, bool bAlly)
```


## gx_set_player_vision_to
```sq
void gx_set_player_vision_to(int playerID, int otherPlayerID, bool bVision)
```


## gx_is_player_vision_to
```sq
bool gx_is_player_vision_to(int playerID, int otherPlayerID)
```


## gx_set_player_allied_victory
```sq
void gx_set_player_allied_victory(int playerID, bool bAlliedVictory)
```


## gx_is_player_allied_victory
```sq
bool gx_is_player_allied_victory(int playerID)
```


## gx_str_color_username
```sq
string gx_str_color_username(ComplexColor color, string username)
```

Equivalent To / Implementation:
```sq
function gx_str_color_username(ComplexColor color, string username)
{
    return gx_str_encode_complex_color(color) + username
}
```

## gx_str_color_username_2
```sq
string gx_str_color_username_2(ComplexColor complexColor, string username)
```

Equivalent To / Implementation:
```sq
function gx_str_color_username_2(ComplexColor complexColor, string username)
{
    return Unicode.Special_PushColor
    + gx_str_color_username(complexColor, username)
    + Unicode.Special_PopColor
}
```

## gx_sound2d_create
```sq
int gx_sound2d_create(table params = {})
```

```sq
table params = {
    string m_sound,         # name of sound to play
    string m_soundPack,     # will play random sound from soundpack
    int m_forceIDs[],       # forceIDs that can hear the sound
    int m_playerIDs[],      # playerIDs that can hear the sound
    float m_volume = 1,     # Optional, volume multiplier (default = 1)
    float m_pitch = 1,      # Optional, pitch of sound (default = 1)
    bool m_bLoop = false    # Optional, controls if sound should loop
}
```

- You are required to set either `m_sound` or `m_soundPack` (but not both).
- If neither `m_forceIDs` nor `m_playerIDs` are set, sound will be heard by all players
- returns the `soundID`
## gx_sound2d_destroy
```sq
void gx_sound2d_destroy(int soundID)
```

- Will force a sound to stop and then be destroyed
- This is the only way to stop a sound that is looping (`m_bLoop = true`)
- After calling this, `gx_sound2d_is_playing` will return `false`
- It is not required to call this. Sound will automatically be destroyed when it is finished playing (assuming not looping).
## gx_sound2d_modify
```sq
void gx_sound2d_modify(int soundID, table params = {})
```

```sq
table params = {
    float m_volume,     # Optional, volume multiplier
    float m_pitch       # Optional, pitch of sound
}
```

## gx_sound2d_is_playing
```sq
bool gx_sound2d_is_playing(int soundID)
```

- returns `true` if sound is currently playing
## gx_sound3d_create
```sq
int gx_sound3d_create(table params = {})
```

```sq
table params = {
    string m_sound,         # name of sound to play
    string m_soundPack,     # play random sound from soundpack
    int m_unitID,           # Optional, unit for sound to attach to
    bool m_bStopSoundOnUnitDeath,   # Optional, default true if m_unitID is set
    Float2 m_pos2d,         # Optional, 2d position for sound
    Float3 m_pos3d,         # Optional, 3d position for sound
    float m_radius = 0,     # Optional, sound radius, default = 0
    float m_volume = 1,     # Optional, volume multiplier (default = 1)
    float m_pitch = 1,      # Optional, pitch of sound (default = 1)
    bool m_bLoop = false                    # Optional, controls if sound should loop
    bool m_bRandomLoopStartTime = false     # Optional
}
```

- Only one of `m_unitID`, `m_pos2d`, `m_pos3d` should be set
- Only one of `m_sound` or `m_soundPack` should be set
- Sound will only be played if current player has vision of circle created by the position of the sound and `m_radius`
- returns the `soundID`
## gx_sound3d_destroy
```sq
void gx_sound3d_destroy(int soundID)
```

- Will force a sound to stop and then be destroyed
- This is the only way to stop a sound that is looping (`m_bLoop = true`)
- After calling this, `gx_sound3d_is_playing` will return `false`
- It is not required to call this. Sound will automatically be destroyed when it is finished playing (assuming not looping).
## gx_sound3d_modify
```sq
void gx_sound3d_modify(int soundID, table params = {})
```

```sq
table params = {
    float m_volume,     # Optional, volume multiplier
    float m_pitch,      # Optional, pitch of sound
    Float2 m_pos2d,     # Optional
    Float3 m_pos3d      # Optional
}
```

- `m_pos2d` and `m_pos3d` will be ignored if sound is attached to a unit
## gx_sound3d_is_playing
```sq
bool gx_sound3d_is_playing(int soundID)
```

- returns `true` if sound is currently playing
## gx_str_parse_command
```sq
string[] gx_str_parse_command(string cmd)
```

- splits a string based whitespace and handles quotes properly
- useful when handling the `EventType.TextCommand` event
## gx_convert_to_str
```sq
string gx_convert_to_str(mixed val)
```

- Safe function to convert a value to string
- returns `""` on failure
## gx_convert_to_int
```sq
int gx_convert_to_int(mixed val)
```

- Safe function to convert a value to integer
- returns `0` on failure
## gx_convert_to_float
```sq
float gx_convert_to_float(mixed val)
```

- Safe function to convert a value to float
- returns `0.0` on failure
## gx_color_srgba_to_hex4
```sq
int gx_color_srgba_to_hex4(Float4 srgba)
```


## gx_color_srgb_to_hex3
```sq
int gx_color_srgb_to_hex3(Float3 srgb)
```


## gx_color_hsva_to_srgba
```sq
Float4 gx_color_hsva_to_srgba(Float4 hsva)
```


## gx_color_srgba_to_hsva
```sq
Float4 gx_color_srgba_to_hsva(Float4 srgba)
```


## gx_color_hsv_to_srgb
```sq
Float3 gx_color_hsv_to_srgb(Float3 hsv)
```


## gx_color_srgb_to_hsv
```sq
Float3 gx_color_srgb_to_hsv(Float3 srgb)
```


## gx_color_hex3_to_hex4
```sq
int gx_color_hex3_to_hex4(int hex3, int alpha = 0xFF)
```


## gx_color_hex4_to_hex3
```sq
int gx_color_hex4_to_hex3(int hex4)
```


## gx_color_hex4_to_srgba
```sq
Float4 gx_color_hex4_to_srgba(int hex4)
```


## gx_color_hex3_to_srgb
```sq
Float3 gx_color_hex3_to_srgb(int hex3)
```


## gx_draw_glow_image
```sq
void gx_draw_glow_image(table params)
```

```sq
table params = {
    string m_img,                   # Required, Icon Name
    AABR_int m_aabr,                # AABR to draw to
    string m_location,              # Location to draw to
    AABR_int m_excludeAABRs[],      # Optional, AABRs not to draw to
    string m_excludeLocations[],    # Optional, locations not to draw to
}
```

- `m_img` must be set
- Exactly one of `m_abbr` or `m_location` must be set
## gx_get_sim_image_colors
```sq
int[] gx_get_sim_image_colors(table params)
```

```sq
table params = {
    string m_img    # Required, Icon Name
}
```

- Returns all the pixels in the image in hex3 format
- Alpha channel is ignored and not returned
## gx_decal_create
```sq
int gx_decal_create(table params)
```

```sq
table params = {
    string m_preset,                # decal preset
    int m_alphaFn,
    int m_colorFn,
    bool m_bAlwaysDisplay,          # ignore fog of war checks
    bool m_bDisplayOnMinimap,
    Float4 m_color,                 # srgb with alpha
    Float2 m_pos,
    float m_rotation,               # radians
    Float2|float m_size,            # size, can either be float or Float2
    string m_tag,
    string m_img,                   # icon to use
    float m_speedFactor,            # animation speed if m_img is animated GIF
    bool m_bOverlayOnSpace,
    bool m_bOverlayOnNormalTerrain
}
```

- create decal with properties, all fields are optional
- only one (or zero) of `m_size` or `m_size2d` should be set
## gx_decal_modify
```sq
void gx_decal_modify(int decalID, table params)
```

```sq
table params = {
    int m_alphaFn,
    int m_colorFn,
    bool m_bAlwaysDisplay,      # ignore fog of war checks
    bool m_bDisplayOnMinimap,
    Float4 m_color,             # srgb with alpha
    Float2 m_pos,
    float m_rotation,           # radians
    float m_size,
    Float2 m_size,              # size, can either be Float2 or float
    string m_tag,
    string m_img,               # icon to use
    float m_speedFactor,        # animation speed if m_img is animated GIF
    bool m_bOverlayOnSpace,
    bool m_bOverlayOnNormalTerrain
}
```

- modify/overwrite decal properties, all fields are optional
- only one (or zero) of `m_size` or `m_size2d` should be set
## gx_decal_destroy
```sq
void gx_decal_destroy(int decalID)
```

- remove the decal from game
## gx_decal_get_all_by_tag
```sq
int[] gx_decal_get_all_by_tag(string decalTag)
```

- return all decalIDs that have their `m_tag` set to `tag`
## gx_decal_get_by_tag
```sq
int gx_decal_get_by_tag(string decalTag)
```


## gx_decal_query
```sq
int[] gx_decal_query(table params)
```

```sq
table params = {
    AABR_float m_aabrs[],         # Optional
    string m_locations[],   # Optional
    bool m_bAll = false     # Optional, default false
}
```

- Searches inside all of the provided aabrs and locations for decals
- Query for decals inside `m_aabrs` and `m_locations`.
- Setting `m_bAll` to true will return all decals on the map
## gx_rand_unit_vec2
```sq
Float2 gx_rand_unit_vec2()
```


## gx_rand_unit_vec3
```sq
Float3 gx_rand_unit_vec3()
```


## gx_rand_unit_vec4
```sq
Float4 gx_rand_unit_vec4()
```


## gx_unit_vec_or_random
```sq
FloatN gx_unit_vec_or_random(FloatN val)
```

```sq
Float2 gx_unit_vec_or_random(Float2 val)
Float3 gx_unit_vec_or_random(Float3 val)
Float4 gx_unit_vec_or_random(Float4 val)
```

- Computes the unit vector of `v`.
- Will return random unit vector if `v` has magnitude of `0`.
## gx_unit_vec_or_zero
```sq
FloatN gx_unit_vec_or_zero(FloatN val)
```

```sq
Float2 gx_unit_vec_or_zero(Float2 val)
Float3 gx_unit_vec_or_zero(Float3 val)
Float4 gx_unit_vec_or_zero(Float4 val)
```

- Computes the unit vector of `v`.
- Will return zero-magnitude vector if unit vector `v` has magnitude of `0`.
## gx_shuffle_array
```sq
void gx_shuffle_array(object vals[], Random r)
```

- Shuffles/randomizes items in array using the passed in `Random` object
## gx_terrain_offset_z_add
```sq
void gx_terrain_offset_z_add(Int2 vertexPos, float offset)
```


## gx_terrain_offset_z_set
```sq
void gx_terrain_offset_z_set(Int2 vertexPos, float offset)
```


## gx_terrain_offset_z_get
```sq
float gx_terrain_offset_z_get(Int2 vertexPos)
```


## gx_terrain_offset_z_add_2
```sq
void gx_terrain_offset_z_add_2(table params)
```

```sq
table params = {
    AABR_int m_aabrs[],     # Optional
    string m_locations[],   # Optional
    Int2 m_vertices[],      # Optional
    float m_val,            # Required
}
```

## gx_terrain_offset_z_set_2
```sq
void gx_terrain_offset_z_set_2(table params)
```

```sq
table params = {
    AABR_int m_aabrs[],     # Optional
    string m_locations[],   # Optional
    Int2 m_vertices[],      # Optional
    float m_val,            # Required
}
```

## gx_aabr_contains
```sq
bool gx_aabr_contains(AABR aabr, Float2 pt)
```


## gx_aabr_contains_or_touching
```sq
bool gx_aabr_contains_or_touching(AABR aabr, Float2 pt)
```


## gx_create_effect
```sq
int gx_create_effect(table params)
```

```sq
table params = {
    EffectType m_type,
    Float2 m_pos,
    int m_duration,
    Float4 m_color,     # srgb
    int m_playerID,
    int m_unitID
}
```

- Creates the Effect of type `m_type` and returns the Effect ID
## gx_destroy_effect
```sq
void gx_destroy_effect(int effectID)
```

- Destroys effect if it can be removed
## gx_create_nuke_unit
```sq
int gx_create_nuke_unit(table params)
```

```sq
table params = {
    float m_damage,
    int m_playerID,
    Float2 m_pos,
    float m_radius
}
```

- Creates a nuke unit
## gx_triangle_lerp
```sq
float gx_triangle_lerp(float begin, float end, float period, float x)
```

- Lerp function
## gx_queue_command
```sq
void gx_queue_command(int unit_ids[], CommandType command, table params = {}, bool bQueueCommand = false)
```

```sq
table params = {
    int m_unitID,            # unit to target
    string m_location,     # location to target
    Float2 m_pos,          # position to target
}
```

- only one (or zero) unit_id, m_location, m_pos should be set
- some commands/spells only work when certain params are set
- (i.e., a spell that can only target units cannot target a `m_pos` or `m_location`)
- `CommandType` can also be a spell identifier
- if `bQueueCommand` is `true`, appends the command in the unit's command queue, otherwise command queue beforehand
## gx_force_select_units
```sq
void gx_force_select_units(int playerID, int unitIDs[])
```

- clears player's unit selection, and sets unitIDs as new selection
## gx_add_left_side_message
```sq
int gx_add_left_side_message(string msg, table params = {})
```

```sq
table params = {
    int m_forceIDs[],
    int m_playerIDs[],
    int m_duration,     # default: 100, (5 seconds)
    float m_fontSize    # default: 30
}
```

- Adds an event message visible on left side of screen
- Message will be visible to all players that match `m_forceIDs` or `m_playerIDs`. If both `m_forceIDs` and `m_playerIDs` are both unset, message will be displayed to all players
- Set `m_duration` to `-1` to have the message last forever. You must call `gx_delete_left_side_message` or `gx_delete_all_left_side_messages` to remove messages with infinite duration.
- Returns the `msgID` of the message
## gx_edit_left_side_message
```sq
void gx_edit_left_side_message(int msgID, table params)
```

```sq
table params = {
    string m_msg
}
```

- Edits the left side message that has `msgID`
## gx_delete_left_side_message
```sq
void gx_delete_left_side_message(int msgID)
```

- Deletes the left side message that has `msgID`
## gx_delete_all_left_side_messages
```sq
void gx_delete_all_left_side_messages()
```

- Deletes all left side messages
## gx_display_ui_elements
```sq
void gx_display_ui_elements(table params = {})
```

```sq
table params = {
    bool m_bAll,
    bool m_bArmyCount,
    bool m_bIdleWorkers,
    bool m_bNumJeeps,
    bool m_bNotEnoughSupply,
    bool m_bResources,
    bool m_bClock,
    int m_forceIDs[],
    int m_playerIDs[]
}
```

## gx_add_center_message
```sq
int gx_add_center_message(string msg, table params = {})
```

```sq
table params = {
    int m_forceIDs[],
    int m_playerIDs[],
    int m_duration,     # default: 100, (5 seconds)
}
```

- displays a player event message for player in middle of their screen for matching players
- if `m_duration` is `-1` message will be displayed forever until `gx_clear_center_messages` or `gx_clear_center_message_by_id` is called.
- returns `msgID` that can be used by `gx_clear_center_message_by_id` if needed.
## gx_clear_center_messages
```sq
void gx_clear_center_messages(table params = {})
```

```sq
table params = {
    int m_forceIDs[],
    int m_playerIDs[]
}
```

- clears all messages for players match params
- if both `m_forceIDs` and `m_playerIDs` are empty, messages will be cleared for all players
## gx_update_map_hints
```sq
void gx_update_map_hints(table params)
```

```sq
table params = {
    int m_forceIDs[],
    int m_playerIDs[],
    string m_button,
    string m_description,
    string m_hover,
    bool m_bDisplay
}
```

## gx_clear_center_message_by_id
```sq
void gx_clear_center_message_by_id(int msgID)
```

- clear message with msgID `msgID`
## gx_clear_terrain_paint
```sq
void gx_clear_terrain_paint(table params)
```

```sq
table params = {
    string m_locations[],
    AABR_float m_aabrs[]
}
```

- Allowed in both gx_map_init and gx_sim_* stages
## gx_paint_terrain
```sq
void gx_paint_terrain(table params)
```

```sq
table params = {
    string m_location,
    AABR_float m_aabr,
    string m_img,
    Float4 m_srgba
}
```

- only one of `m_location` or `m_aabr` should be set.
- Allowed in both gx_map_init and gx_sim_* stages
## gx_clear_resource_ui_items
```sq
void gx_clear_resource_ui_items(table params = {})
```

```sq
table params = {
    int m_playerIDs[],
    int m_forceIDs[]
}
```

## gx_add_resource_ui_item
```sq
void gx_add_resource_ui_item(table params = {})
```

```sq
table params = {
    int m_playerIDs[],
    int m_forceIDs[],
    Expr<int> m_val,
    Expr<int> m_max,
    Expr<bool> m_bDisplayRed,
    string m_img
}
```

## gx_get_common_uds
```sq
string[] gx_get_common_uds(table params = {})
```

```sq
used for filtering, optional.
table params = {
    bool m_bStructure,
    Race m_race
}
```

## gx_get_ud_race
```sq
Race gx_get_ud_race(string udName)
```


## gx_get_ud_auto_attack_anims
```sq
string[] gx_get_ud_auto_attack_anims(string udName)
```


## gx_get_num_attacks_in_ud_auto_attack_anim
```sq
int gx_get_num_attacks_in_ud_auto_attack_anim(string udName, string animName)
```


## gx_is_ud_auto_attack_anim_for_siege_mode
```sq
bool gx_is_ud_auto_attack_anim_for_siege_mode(string udName, string animName)
```


## gx_is_ud_auto_attack_anim_for_burrow
```sq
bool gx_is_ud_auto_attack_anim_for_burrow(string udName, string animName)
```


## gx_is_ud_auto_attack_anim_for_normal
```sq
bool gx_is_ud_auto_attack_anim_for_normal(string udName, string animName)
```


## gx_set_terrain_unpassable_color
```sq
void gx_set_terrain_unpassable_color(int slot, Float3 colorSRGB)
```

- slot should be `[0-15]`
## gx_get_terrain_unpassable_color
```sq
Float3 gx_get_terrain_unpassable_color(int slot)
```

- slot should be `[0-15]`
## gx_set_terrain_transparent_color
```sq
void gx_set_terrain_transparent_color(int slot, Float4 colorSRGB)
```

- slot should be `[0-15]`
## gx_get_terrain_transparent_color
```sq
Float4 gx_get_terrain_transparent_color(int slot)
```

- slot should be `[0-15]`
## gx_set_terrain_glow_color
```sq
void gx_set_terrain_glow_color(int slot, Float3 colorSRGB)
```

- slot should be `[0-31]`
## gx_get_terrain_glow_color
```sq
Float3 gx_get_terrain_glow_color(int slot)
```

- slot should be `[0-31]`
## gx_to_debug_string
```sq
string gx_to_debug_string(object obj, bool bVerbose = false)
```

- can use this for debugging
- returns string for table/array/object
- do not rely on output staying the same
- output may differ depending on game version
## gx_unit_image_set
```sq
void gx_unit_image_set(int unitID, int index, string|null value)
```

- allows you to override the image a unit is displaying for the slot at `index`
- if `value` is an empty string, image will not be displayed for that slot
- if `value` is `null`, the image will fall back to default image within the `ud`
## gx_unit_image_get
```sq
string|null gx_unit_image_get(int unitID, int index)
```

- returns the overridden image at `index`
## gx_unit_image_get_resolved
```sq
string gx_unit_image_get_resolved(int unitID, int index)
```

- returns the actual image the unit is showing at the slot at `index`
## gx_unit_image_get_ud_count
```sq
int gx_unit_image_get_ud_count(string ud)
```

- returns number of image slots for the `ud`
- Expects `ud`! Not `unitID`..
## gx_bank_init
```sq
void gx_bank_init(string bankName)
```

- Must be called in `gx_map_init` stage
- You must call this for every bank file you plan to use, otherwise corresponding bank operations will be no-ops.
- Maximum 32 characters, cannot be empty string.
- Valid Characters: `[A-Z]`, `[a-z]`, `-`, and `_`
## gx_bank_get_keys
```sq
string[] gx_bank_get_keys(string bankName, int playerID)
```

- Must be called in `gx_sim_*` stage
- Returns all keys in the bank file
## gx_bank_get
```sq
mixed gx_bank_get(string bankName, int playerID, string key)
```

- Must be called in `gx_sim_*` stage
- returns a copy of the data in the bank file for `key`
- returns `null` if `key` does not exist
## gx_bank_get_or_default
```sq
mixed gx_bank_get_or_default(string bankName, int playerID, string key, mixed defaultValue)
```

- Must be called in `gx_sim_*` stage
- `mixed` can be `int`, `float`, `bool`, `string`, `array`, or `table`
- Tries to get value associated with `key`, if it does not exist, `defaultValue` will be returned.
## gx_bank_has_key
```sq
bool gx_bank_has_key(string bankName, int playerID, string key)
```

- Must be called in `gx_sim_*` stage
- returns `true` if `key` exists
- equivalent to calling `gx_bank_get(bankName, playerID, key) != null`
## gx_bank_set
```sq
gx_bank_set (2 overloads)
```

```sq
void gx_bank_set(string bankName, int playerID, string key, mixed val)
void gx_bank_set(string bankName, int playerIDs[], string key, mixed val)
```

- `mixed` can be `int`, `float`, `bool`, `string`, `array`, or `table`
- Must be called in `gx_sim_*` stage
- Makes a deep copy of `val` and stores it into the bank file
## gx_bank_delete
```sq
gx_bank_delete (2 overloads)
```

```sq
void gx_bank_delete(string bankName, int playerID, string key)
void gx_bank_delete(string bankName, int playerIDs[], string key)
```

- Must be called in `gx_sim_*` stage
- Deletes the key in the bank file
## gx_bank_clear
```sq
gx_bank_clear (2 overloads)
```

```sq
void gx_bank_clear(string bankName, int playerID)
void gx_bank_clear(string bankName, int playerIDs[])
```

- Must be called in `gx_sim_*` stage
- Removes all data in bank file
## gx_bank_empty
```sq
bool gx_bank_empty(string bankName, int playerID)
```

- Must be called in `gx_sim_*` stage
- Returns `true` if bank file is empty
## gx_is_unit_on_location
```sq
gx_is_unit_on_location (2 overloads)
```

```sq
bool gx_is_unit_on_location(int unitID, string location)
bool gx_is_unit_on_location(int unitID, string locations[])
```

- returns `true` if unit is on `location`
- returns `true` if unit is on at least one location in `locations`
## gx_rotate_point_ccw
```sq
Vec2 gx_rotate_point_ccw(Vec2 pt, float theta)
```

- Rotates `Vec2 pt` point counter clockwise
## gx_rotate_point_around_point_ccw
```sq
Vec2 gx_rotate_point_around_point_ccw(Vec2 pt, Vec2 centerPt, float theta)
```

- Rotates `Vec2 pt` counter clockwise around `Vec2 centerPt`
## gx_clear_terrain_heights
```sq
void gx_clear_terrain_heights(table params = {})
```

```sq
table params = {
    string m_locations = [],
    AABR m_aabrs = [],
    string m_triangleGroups = []
}
```

- Resets all terrain vertex heights for all vertices inside `m_locations`, `m_aabrs`, and `m_triangleGroups`
- If none of `m_locations`, `m_aabrs`, `m_triangleGroups` is set, all vertices on map will have their heights reset
## gx_callback_unit_research_gunship_starshot
```sq
void gx_callback_unit_research_gunship_starshot(int gunshipID, string researchName, int researchLevel)
```

- Default callback that is used when Gunship researches the "StarShot" upgrade
## gx_callback_unit_research_gunship_big_gun
```sq
void gx_callback_unit_research_gunship_big_gun(int gunshipID, string researchName, int researchLevel)
```

- Default callback that is used when Gunship researches the "Sniper" upgrade
## gx_callback_unit_research_gunship_chaingun
```sq
void gx_callback_unit_research_gunship_chaingun(int gunshipID, string researchName, int researchLevel)
```

- Default callback that is used when Gunship researches the "ChainGun" upgrade
## gx_callback_player_research_brute_health
```sq
void gx_callback_player_research_brute_health(int playerID, string researchName, int researchLevel)
```

- Default callback that is used when "BruteArmorUpgrade" is researched
## gx_callback_player_research_brute_spinner_hat
```sq
void gx_callback_player_research_brute_spinner_hat(int playerID, string researchName, int researchLevel)
```

- Default callback that is used when "SpinnerHat" is researched
## gx_is_event_queue_empty
```sq
void gx_is_event_queue_empty()
```

- Check if event queue is empty.
## gx_pop_event_from_queue
```sq
Event gx_pop_event_from_queue()
```

- Pop event from event queue.
## gx_include
```sq
void gx_include(string filepath)
```

- Includes filename in current compilation.
- A file is only included once by gx_include; subsequent calls are ignored.
- Typically called at the top of your drift script file.
## gx_set_sim_prop
```sq
void gx_set_sim_prop(SimProp prop, mixed val)
```


## gx_get_sim_prop
```sq
mixed gx_get_sim_prop(SimProp prop)
```


## gx_get_unit_prop
```sq
mixed gx_get_unit_prop(UnitProp prop, int unitID)
```


## gx_set_unit_prop
```sq
gx_set_unit_prop (2 overloads)
```

```sq
void gx_set_unit_prop(UnitProp prop, int unitID, mixed val)
void gx_set_unit_prop(UnitProp prop, int unitIDs[], mixed val)
```

## gx_add_unit_prop
```sq
gx_add_unit_prop (2 overloads)
```

```sq
void gx_add_unit_prop(UnitProp prop, int unitID, mixed val)
void gx_add_unit_prop(UnitProp prop, int unitIDs[], mixed val)
```

## gx_get_ud_prop
```sq
mixed gx_get_ud_prop(UdProp prop, string udName)
```

- Get unit data property
## gx_set_ud_prop
```sq
gx_set_ud_prop (2 overloads)
```

```sq
void gx_set_ud_prop(UdProp prop, string udName, mixed val)
void gx_set_ud_prop(UdProp prop, string udNames[], mixed val)
```

- Set unit data property
## gx_get_location_prop
```sq
mixed gx_get_location_prop(LocationProp prop, string locationName)
```


## gx_set_location_prop
```sq
gx_set_location_prop (2 overloads)
```

```sq
void gx_set_location_prop(LocationProp prop, string locationName, mixed val)
void gx_set_location_prop(LocationProp prop, string locationNames[], mixed val)
```

## gx_get_player_prop
```sq
mixed gx_get_player_prop(PlayerProp prop, int playerID)
```


## gx_set_player_prop
```sq
gx_set_player_prop (2 overloads)
```

```sq
void gx_set_player_prop(PlayerProp prop, int playerID, mixed val)
void gx_set_player_prop(PlayerProp prop, int playerIDs[], mixed val)
```

## gx_add_player_prop
```sq
gx_add_player_prop (2 overloads)
```

```sq
void gx_add_player_prop(PlayerProp prop, int playerID, mixed val)
void gx_add_player_prop(PlayerProp prop, int playerIDs[], mixed val)
```

## gx_get_decal_prop
```sq
mixed gx_get_decal_prop(DecalProp prop, int decalID)
```


## gx_set_decal_prop
```sq
gx_set_decal_prop (2 overloads)
```

```sq
void gx_set_decal_prop(DecalProp prop, int decalID, mixed val)
void gx_set_decal_prop(DecalProp prop, int decalIDs[], mixed val)
```

## gx_get_force_prop
```sq
mixed gx_get_force_prop(ForceProp prop, int forceID)
```


## gx_set_force_prop
```sq
gx_set_force_prop (2 overloads)
```

```sq
void gx_set_force_prop(ForceProp prop, int forceID, mixed val)
void gx_set_force_prop(ForceProp prop, int forceIDs[], mixed val)
```

## gx_add_force_prop
```sq
gx_add_force_prop (2 overloads)
```

```sq
void gx_add_force_prop(ForceProp prop, int forceID, mixed val)
void gx_add_force_prop(ForceProp prop, int forceIDs[], mixed val)
```

## gx_is_map_init
```sq
bool gx_is_map_init()
```

- returns `true` if in `gx_map_init` stage of script
## gx_get_common_seed
```sq
int gx_get_common_seed()
```

- returns a common random int that is the same in `gx_map_init` and `gx_sim_*` stages.
## hash
```sq
int hash(mixed object, ...)
```

- internally invokes all objects `_hash()` meta-function and combines the hashes together
## object_id
```sq
int object_id(object obj)
```

- returns a unique object id for class instances, arrays, and tables
- return 0 for other types
## rand_int
```sq
int rand_int(int min, int max)
```

- returns random number from `[min max]`
## rand_float
```sq
float rand_float(float min, float max)
```

- returns random number from `[min max]`
## rand
```sq
int rand()
```

- returns 32-bit random number from `[0, +2147483647]`, or (`0x7FFFFFFF`)
## rand_signed
```sq
int rand_signed()
```

- returns 32-bit random number from `[-2147483648, +2147483647]`
## rand64
```sq
int rand64()
```

- returns random number from `[0, +9223372036854775807]`
## rand64_signed
```sq
int rand64_signed()
```

- returns random number from `[-9223372036854775808, +9223372036854775807]`
## sqrt
```sq
float sqrt(float x)
```

- returns square root of x
## sin
```sq
float sin(float x)
```

- return sin of x
## asin
```sq
float asin(float x)
```

- arcsin of x
## cos
```sq
float cos(float x)
```

- return cos of x
## acos
```sq
float acos(float x)
```

- arccos of x
## tan
```sq
float tan(float x)
```

- return tan of x
## atan
```sq
float atan(float x)
```

- arctan of x
## atan2
```sq
float atan2(float y, float x)
```

- Computes the arc tangent of `y / x` using the signs of arguments to determine the correct quadrant
## lerp
```sq
float lerp(float x0, float x1, float t)
```

- linearly interpolate x -> y based on `[0, 1]`
## floor
```sq
float floor(float x)
```


## ceil
```sq
float ceil(float x)
```


## fmod
```sq
float fmod(float val, float divisor)
```

- floating-point remainder function
- this is slighly different than the `%` operator
    - `fmod` follows truncated division semantics (Similar to `C`)
        - Sign will always be same as numerator
    - `%` follows floor division semantics (Similar to `Python 3`)
        - Sign will always be same as denominator

```sq
# fmod function:
fmod(5, 3)          # +2.0
fmod(-5, 3)         # -2.0
fmod(5, -3)         # +2.0
fmod(-5, -3)        # -2.0

# % Operator:
5.0 % 3.0           # +2.0
-5.0 % 3.0          # +1.0
5.0 % -3.0          # -1.0
-5.0 % -3.0         # -2.0
```

## getroottable
```sq
table getroottable()
```

- get DriftScript's internal "root" table
- this table contains all of the global functions and constants

```sq
local rt = getroottable();
foreach (key, val in rt)
{
    print(key + ": " + val)
}
```

## getstackinfos
```sq
table getstackinfos(int level)
```


## assert
```sq
void assert(bool expr [, string msg])
```


## print
```sq
void print(string msg)
```

- print message to all players in game
- also outputs to console in map editor
- see `gx_print` for more functionality
## compilestring
```sq
function compilestring(string str)
```


## newthread
```sq
thread newthread(function fn)
```


## suspend
```sq
mixed suspend(mixed val, ...)
```


## array
```sq
[] array(int size = 0, mixed fill = null)
```

```sq
int array.len()
array.append(val)
array.extend(array)
array.empty()
array.push(val)
array.pop()
array.top()
array.insert(idx, val)
array.remove(idx)
array.resize([size], [fill])
array.reverse()
array.sort([compare_func])
array.slice(start[, end])
array.tostring()
array.clear()
array.map(func(item_value, [item_index], [array_ref]))
array.apply(func(item_value, [item_index], [array_ref]))
array.reduce(func(prevval, curval)[, initializer])
array.filter(func(index, val))
array.find(value)
array.find_ref(value)
```

## type
```sq
string type(object obj)
```


## callee
```sq
function callee()
```


## dummy
```sq
void dummy()
```

- function that does nothing
## abort
```sq
void abort(string msg = "")
```

- essentially: `assert(false, msg)`
## min
```sq
mixed min(mixed x, mixed y)
```

- returns the minimum of x and y
## max
```sq
mixed max(mixed x, mixed y)
```

- returns the maximum of x and y
## abs
```sq
mixed abs(mixed value)
```

- return absolute value of x
## clamp
```sq
mixed clamp(mixed value, mixed minValue, mixed maxValue)
```

- clamps val to be between `min` and `max`
## wrap
```sq
mixed wrap(mixed value, mixed minValue, mixed maxValue)
```

- wraps `val` between interval [`min`, `max`)
```sq
# Examples:
wrap(10, 0, 6)      # returns 4
wrap(5, 0, 6)       # returns 5
wrap(-2, 0, 6)      # returns 4
wrap(6, 0, 6)       # returns 0
```

## pow
```sq
float pow(float val, int exponent)
```


## table
```sq
{} table()
```

```sq
int .len()
bool .empty()
string .tostring()
void .clear()
void .filter(func(key, val))
object[] .keys()
object[] .values()

# delete item:
delete table[key]

# check key in table:
key in table

# check key not in table:
key not_in table
```

## string
```sq
string string(text = "")
```

```sq
int .len()
bool .empty()
int .tointeger([base])
float .tofloat()
string .tostring()
string .replace(search, replace)
bool .contains(search)
bool .startswith(search)
bool .endswith(search)
string[] .split(sep)
string .tolower()
string .toupper()
string .normalchars()
string[] .normalchars_array()
```

## print_debug
```sq
void print_debug(object msg)
```

- Message will only be visible is Map/Script debugging is enabled.
## is_numeric
```sq
bool is_numeric(object obj)
```

- returns `true` is `obj` is `int` or `float`
## Float2
```sq
Vec2 Float2(mixed x, mixed y)
```

- Helper function to create a `Vec2`
## Int2
```sq
Vec2 Int2(mixed x, mixed y)
```

- Helper function to create a `Vec2`
## Float3
```sq
Vec3 Float3(mixed x, mixed y, mixed z)
```

- Helper function to create a `Vec3`
## Int3
```sq
Vec3 Int3(mixed x, mixed y, mixed z)
```

- Helper function to create a `Vec3`
## Float4
```sq
Vec4 Float4(mixed x, mixed y, mixed z, mixed w)
```

- Helper function to create a `Vec4`
## Int4
```sq
Vec4 Int4(mixed x, mixed y, mixed z, mixed w)
```

- Helper function to create a `Vec4`
## AABR_float
```sq
AABR AABR_float(Vec2 minPt, Vec2 maxPt)
```

- Helper function to make AABR
## AABR_int
```sq
AABR AABR_int(Vec2 minPt, Vec2 maxPt)
```

- Helper function to make AABR
