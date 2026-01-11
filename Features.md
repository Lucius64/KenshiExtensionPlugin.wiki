# Features


## Fix NPC faces
Fixed the following three issues related to NPC faces:
* NPCs with different appearances set display the same facial features
* “num morph” does not function as a face pattern, and all values become 0
* Shek's “shaved” setting does not work, causing horns to appear long

## Fix hair display in the character editor
Fixed an issue where hair would be hidden in the character editor window when equipping headgear that doesn't hide hair.

## Fix portrait
Fixed the following two issues related to portraits.:
* The values for “Neck position” and “Shoulder set” are swapped, causing incorrect posture rendering
* The idle stance added or overridden in the mod's custom skeleton file isn't applied to the portrait

## Fix animation override
Fixes an issue where animations can't be overridden correctly.

## Fix spawning of unique characters
Fixed an issue where unique characters couldn't reappear and went missing under the following conditions:
* When the town's state changes
* When squads regenerate due to a decrease in squad size and town population

## Fix unloading of unique characters
Fixed the following two issues:
* Unique characters participating in raids teleporting back to their starting location

  This behavior is intended for unique characters who successfully escape to return to their original lives. It has been modified to exclude them during raids or escort contracts.

* Prisoners/bounty targets being transported by player characters occasionally disappearing in a deceased state when outside the camera's range

## Fix importing of unique prisoners
Fixed an issue where unique prisoners would not appear when importing via “Import Dead NPC” while they were already spawned.

## Fix the unique leader for the Town Raid event
Fixed the following two issues:
* In a campaign with multiple special leaders, if you imprison the first one, the first one will become the leader
* If a campaign is started with a special leader joining the player, enemies will appear near the player

## Fix melee combat XP
Fixed the following issue or counterintuitive behavior related to melee combat XP:

### Weapon skills
* Race bonuses or penalties refer to STAT_WEAPONS
* When blocking, the opponent's skill in “Stronger Opponent Logic” refers to “Melee Defense” or “Martial Arts”
* Race bonuses or penalties are multiplied by your own stats in “Stronger Opponent Logic” instead of the XP

### Martial Arts
* Race bonuses or penalties refer to “Melee Attack” instead of “Martial Arts”
* When an attack is evaded, Race bonus or penalty is multiplied by your own stats in “Stronger Opponent Logic” instead of the XP

### Melee Attack
* When an attack is evaded, Race bonus or penalty is multiplied by your own stats in “Stronger Opponent Logic” instead of the XP

### Melee Defense
* When blocking is successful, Race bonus or penalty is multiplied by your own stats in “Stronger Opponent Logic” instead of the XP

## Fix lockpicking XP
The “exp gain multiplier” affects to lockpicking XP.

## Fix unarmed damage bonus
The “Unarmed Damage Bonus” applies to Martial Arts.

## Fix stat name display
Fixed an issue where the race bonuses and used skills in the Character Editor window didn't display polearms.

## Fix the prosthetic leg movement animation
Fixed an issue where unexpected animations would play when the maximum HP differed significantly between the left and right legs.

## Fix pet recovery speed
Bed effects priority over knockout effects.

## Fix order of HP bar
Fixes an issue where the order of the chest and stomach is reversed.

## Fix the injury calculation
Change the maximum injury location for non-robots from absolute values to percentages to fix the following behaviors:
* When taking minimal cutting damage, Hive become bedridden at their base
* Shek wakes up at 90 HP and resumes work with some debuffs remaining (same for high-HP Mod races)

## Fix the blood when spawning
Fixed an issue where characters would spawn with their health not fully recovered.

## Change the order of armor damage reduction
Change the damage reduction order to prioritize armor with high cut resistance efficiency, resolving the issue where certain equipment combinations caused increased damage from cuts.

Refer to the damage calculation example below to see how this changes.

**Armors**
* Cut resistance efficiency: 60%, Cut resistance: 80%
* Cut resistance efficiency: 90%, Cut resistance: 50%

**Damage**
* Cutting 100 damage to stomach

**Before**
* Total Cut Resistance = 0.8 + (1 - 0.8) * 0.5 = 0.9
* Total Stun Rate = 0.8 * 0.4 + (1 - 0.8) * 0.5 * 0.1 = 0.33
* Cutting damage = 100 * (1 - 0.9) = 10
* Stun = 100 * 0.9 * 0.33 = 29.7

**After**
* Total Cut Resistance = 0.5 + (1 - 0.5) * 0.8 = 0.9
* Total Stun Rate = 0.5 * 0.1 + (1 - 0.5) * 0.8 * 0.4 = 0.21
* Cutting damage = 100 * (1 - 0.9) = 10
* Stun = 100 * 0.9 * 0.21 = 18.9

## Fix global damage multiplier for Crossbow
Fixed an issue where the “global damage multiplier” significantly affected crossbows.

## Fix item becoming stolen goods from player bug
Fixed an issue where taking items out of a backpack placed on the ground would half their sale price.

## Fix housemates inventory refresh
Fixed an issue where items and money in buildings occupied by multiple units (such as the bar in Waystation) would not refresh.

For save data already affected by this bug, loading the building and then saving and reloading will fix it.

## Enable Navigation Mesh cache
Fixed an issue where .hkt files were not saved to the save data or temporary area (such as _current1).
Applying this fix reduces zone load times and prevents falling through walls on load.

If you have the Kenshi CTD fix patch installed, which implements a similar fix, this feature will be automatically disabled.

## Fix town override
Fixed an issue where certain settings would revert to their original values when reloading the city after its state changed.

Also, since raids cannot be initiated when all towns owned by a faction are in a dead state, towns will be set to alive state during override.

## Fix display for distant towns
Fixed an issue where towns loaded during loading sometimes failed to switch to the distant mesh.

## Enable duplicate research on building improvements
Resolves the issue where only one building improvement research could be applied.

Vanilla sets the crossbow turret's power to either 1.05x or 1.1x each time you save and load, but applying this fix will set it to 1.155x.

## Fix crossbow locker
Resolves the issue where the crossbow locker restriction was not functioning.

Since many players are likely exploiting the lack of restrictions, the default setting is now disabled.

## Enable raid events from factions not displayed in the list
Raids from factions not displayed in the faction menu, such as Fogmen and Fishmen, will be activated.

Since this affects the difficulty of base building, it is disabled by default.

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

This feature supports mods created before RE_Kenshi file rebinding functionality was introduced.

## Extension: Bulk Limits
You can set limits on physical changes.

You can set the maximum and minimum skill values for each gender. Setting both to 20 will lock the character at standard size.

## Extension: Idle Stance
Enables modding to randomize the idle stances of randomly generated NPCs.

## Extension: Animation SkillType
Enables modding for animations using SKILL_TURRET.

Also enables WeaponCategory 22 and 23 for animals.

## Extension: Aim Animation
Enables modding to set custom aiming animations for crossbows.

## Player portrait capacity cap
Increases the maximum number of player portraits to 1024.

This feature complements RE_Kenshi “Max. faction size”. It is recommended to use the default setting until necessary.

## Save reputation points
Saves reputation points to the save data. Check “Import Relations” to import it.

## Fix calculation of athletics effect
Fixed an issue where equipping headgear, armor, or shirts would disable the backpack bonus.

## Extension: Animal Armor
Add armour slots to animals.
