# Modder Features
Directions for modders.

Plugin-specific data fields can be configured in FCS by using FCS_extended or merging the included fcs.def file.

## Fix unloading of unique characters
When overriding, unique NPCs from residents will ensure to respawn. Also, unique NPCs from bar squads will become respawnable.

Characters spawned from unique replacement spawns will also be subject to the unique check. However, if that character itself is set as a unique replacement spawn, it will spawn multiple times if the following conditions are met:
* It is alive
* Its hometown differs from the character that has already spawned

## Fix town override
The following settings will be overridden normally:
* is public
* no-foliage range
* type (settings for villages, ruins, etc.)
* town radius mult (*1)

  *1 Since the type affects the town's range, the “town radius mult” is also overridden.
  * TOWN_TOWN = 2500
  * TOWN_VILLAGE = 937.5
  * TOWN_RUINS = 875
  * TOWN_POI = 437.5
  * TOWN_NEST_MARKER = 0
  * TOWN_NULL = 0
  * TOWN_NEST = 625 (town radius mult is disabled)
  * Other type = 1250

## Fix blueprint texture
The material of the ITEM set as the blueprint item in RESEARCH will be assigned to the mesh in the blueprint.

## Enable player involvement


## Extension: Character Dismissal

## Extension: Item Furnace

## Extension: Race Equipment Limits

## Extension: Bulk Limits

## Extension: Idle Stance

## Extension: Aim Animation
