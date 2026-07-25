# Features

Description of the feature.

## TOC

- [Change the order of armor damage reduction](#change-the-order-of-armor-damage-reduction)
- [Enable raid events from factions not displayed in the list](#enable-raid-events-from-factions-not-displayed-in-the-list)
- [Save reputation points](#save-reputation-points)
- [Importing negative money](#importing-negative-money)
- [Fix the Scythe path](#fix-the-scythe-path)
- [Player portrait capacity cap](#player-portrait-capacity-cap)
- [Fix NPC money](#fix-npc-money)
- [Inventory Item Expansion](#inventory-item-expansion)
- [Change the faction of a dismissed character](#change-the-faction-of-a-dismissed-character)
- [Animal Dialogue Package](#animal-dialogue-package)
- [Limit bulk](#limit-bulk)
- [Animal Armor Slots](#animal-armor-slots)
- [Show crossbow and prosthetics crafters](#show-crossbow-and-prosthetics-crafters)
- [Sort Armor Coverage](#sort-armor-coverage)
- [Weapon Model Expansion](#weapon-model-expansion)
- [Armor Expansion](#armor-expansion)
- [Race Limiter Expansion](#race-limiter-expansion)
- [Item Furnace Expansion](#item-furnace-expansion)
- [Item Crafting Expansion](#item-crafting-expansion)
- [Sort idle stances](#sort-idle-stances)
- [Idle stances of Races and Factions](#idle-stances-of-races-and-factions)
- [Animation Expansion](#animation-expansion)
- [Word Swap Expansion](#word-swap-expansion)


## Change the order of armor damage reduction
Change the damage reduction order to prioritize armor with high cut resistance efficiency, resolving the issue where certain equipment combinations caused increased damage from cuts.

Refer to the damage calculation example below to see how this changes.

**Armors**
- Cut resistance efficiency: 60%, Cut resistance: 80%
- Cut resistance efficiency: 90%, Cut resistance: 50%

**Damage**
- Cutting 100 damage to stomach

**Before**
- `Total Cut Resistance = 0.8 + (1 - 0.8) * 0.5 = 0.9`
- `Total Stun Rate = 0.8 * 0.4 + (1 - 0.8) * 0.5 * 0.1 = 0.33`
- `Cutting damage = 100 * (1 - 0.9) = 10`
- `Stun = 100 * 0.9 * 0.33 = 29.7`

**After**
- `Total Cut Resistance = 0.5 + (1 - 0.5) * 0.8 = 0.9`
- `Total Stun Rate = 0.5 * 0.1 + (1 - 0.5) * 0.8 * 0.4 = 0.21`
- `Cutting damage = 100 * (1 - 0.9) = 10`
- `Stun = 100 * 0.9 * 0.21 = 18.9`

## Enable raid events from factions not displayed in the list
Raids from factions not displayed in the faction menu, such as Fogmen and Fishmen, will be activated.

> [!NOTE]
> Since this affects the difficulty of base building, it is disabled by default.

## Save reputation points
Saves reputation points to the save data.

> [!NOTE]
> Check “Import Relations” to import it.

## Importing negative money
Enables the import of negative money.

## Fix the Scythe path
Enables using Steam Workshop mods that contain .phs files without moving them to kenshi/mods.

> [!NOTE]
> This feature supports mods created before RE_Kenshi file rebinding functionality was introduced.

## Player portrait capacity cap
Increases the maximum number of player portraits to 1024.

> [!NOTE]
> This feature complements RE_Kenshi `Max. faction size`. It is recommended to use the default setting until necessary.

## Fix NPC money
Prevents non-merchant units that include animals from spawning with 0 cats.

## Inventory Item Expansion
Provides features to add settings related to character inventory items.

## Change the faction of a dismissed character
Enables modding of changing the faction belonging to dismissed characters.

## Animal Dialogue Package
Provides features to set individual dialog packages for each animal.

## Limit bulk
You can set limits on physical changes.

You can set the maximum and minimum skill values for each gender. Setting both to 20 will lock the character at standard size.

## Animal Armor Slots
Add armour slots to animals.

## Show crossbow and prosthetics crafters
Displays the crafter's information in the tooltips for crossbows and prosthetics.

## Sort Armor Coverage
Sort armor coverage by body part type.

## Weapon Model Expansion
Add the following weapon stats modifiers to weapon models.

- Cutting Damage
- Blunt Damage
- Pierce Damage
- Race Damage
- Bleeding
- Indoors Bonus
- Weapon Length
- Required Strength
- Armour Penetration

## Armor Expansion
Provides features to add settings such as crafting time multipliers to armor.

## Race Limiter Expansion
Enables modding of race-specific prosthetic limbs.

## Item Furnace Expansion
Enables modding of the Item Furnace's inventory size and the types of items it can store.

## Item Crafting Expansion
Add the following features at this time.

- Sort the production list by name dictionary order
- Forge capable of crafting only specific weapons

## Sort idle stances
Sorts idle stances by mod load order and dictionary order of names.

## Idle stances of Races and Factions
Enables modding to randomize the idle stances of randomly generated NPCs.

## Animation Expansion
Add the following features at this time.

- Enables modding for animations using `SKILL_TURRET`.

   Also enables WeaponCategory 22 and 23 for animals.

- Enables modding to set custom aiming animations for crossbows.

## Word Swap Expansion
Provides features to add color codes used by the UI to Word Swap. It also fixes a bug where, in certain dialog structures, the conditions assigned to Word Swap could not correctly reference the intended targets.

## Research Expansion
Provides features to customize equipment blueprints. It also provides features to set equipment blueprints as research requirements and as research to be learned at the start.

## Special Combat Techniques
Provides features to set specific combat techniques for each weapon, character, race, and faction.

## Ranged Weapon Expansion
Skill requirements and racial damage will now actually work.

## Shopping Expansion
The daily wages for non-merchant units will now actually work.

> [!NOTE]
> To make room in their inventory, NPCs who start shopping will discard some of their items.

## Combat Expansion
If a character is caught in an attack intended for someone other than themselves, they will attempt to dodge. They will also attempt to dodge when they are about to be hit by a ranged attack.

## Change the block chance
Changing the formula for the block chance multiplier against martial arts attacks.

**Before**
(`blocker's unarmed skill` - 0.75) / 0.35
max: 1.1, min: 0.5

**After**
`blocker's unarmed skill` * 0.006 + 0.5
max: 1.1, min: 0.5

## Fix Damage Calculation
The following issues will be fixed:
- Stun damage based on cut resistance efficiency is not displayed when `Show damage floaters` is set to `Full info` and blunt damage is less than 1.
- Armor penetration does not affect stun damage based on cut resistance efficiency.
- When armor penetration is negative, the total damage reduction cap from equipment is set to 90%.

## Fix Inventory::getEquippedArmour
Armor in belt slots will now be included in the following actions and events:
- Removal of uniform tags upon hiring
- Confiscation of equipment
- Destruction of armor by the Peeler Machine
- etc.