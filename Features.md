# Features

Description of the feature.

## TOC

- [Change the order of armor damage reduction](#change-the-order-of-armor-damage-reduction)
- [Enable raid events from factions not displayed in the list](#enable-raid-events-from-factions-not-displayed-in-the-list)
- [Sort idle stances](#sort-idle-stances)
- [Extension: Character Dismissal](#extension-character-dismissal)
- [Extension: Item Furnace](#extension-item-furnace)
- [Extension: Race Equipment Limits](#extension-race-equipment-limits)
- [Extension: Scythe Path](#extension-scythe-path)
- [Extension: Bulk Limits](#extension-bulk-limits)
- [Extension: Idle Stance](#extension-idle-stance)
- [Extension: Animation SkillType](#extension-animation-skilltype)
- [Extension: Aim Animation](#extension-aim-animation)
- [Player portrait capacity cap](#player-portrait-capacity-cap)
- [Save reputation points](#save-reputation-points)
- [Extension: Animal Armor](#extension-animal-armor)
- [Extension: Crafting item](#extension-crafting-item)
- [Extension: Weapon](#extension-weapon)
- [Extension: Dialogue](#extension-dialogue)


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

## Sort idle stances
Sorts idle stances by mod load order and dictionary order of names.

## Extension: Character Dismissal
Enables modding of changing the faction belonging to dismissed characters.

## Extension: Item Furnace
Enables modding of the Item Furnace's inventory size and the types of items it can store.

## Extension: Race Equipment Limits
Enables modding of race-specific prosthetic limbs.

## Extension: Scythe Path
Enables using Steam Workshop mods that contain .phs files without moving them to kenshi/mods.

> [!NOTE]
> This feature supports mods created before RE_Kenshi file rebinding functionality was introduced.

## Extension: Bulk Limits
You can set limits on physical changes.

You can set the maximum and minimum skill values for each gender. Setting both to 20 will lock the character at standard size.

## Extension: Idle Stance
Enables modding to randomize the idle stances of randomly generated NPCs.

## Extension: Animation SkillType
Enables modding for animations using `SKILL_TURRET`.

Also enables WeaponCategory 22 and 23 for animals.

## Extension: Aim Animation
Enables modding to set custom aiming animations for crossbows.

## Player portrait capacity cap
Increases the maximum number of player portraits to 1024.

> [!NOTE]
> This feature complements RE_Kenshi `Max. faction size`. It is recommended to use the default setting until necessary.

## Save reputation points
Saves reputation points to the save data.

> [!NOTE]
> Check “Import Relations” to import it.

## Extension: Animal Armor
Add armour slots to animals.

## Extension: Crafting item
Add the following features at this time.

- Sort the weapon production list by mod load order and StringID dictionary order
- Forge capable of crafting only specific weapons

  In this case, the production list order follows the same rules as armor and items.

## Extension: Weapon
Add the following weapon stats modifiers to weapon models.

- Cutting Damage
- Blunt Damage
- Bleeding
- Indoors Bonus
- Weapon Length
- Required Strength

## Extension: Dialogue
Add the following features at this time.

- Animal dialogue package
