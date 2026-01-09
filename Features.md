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
