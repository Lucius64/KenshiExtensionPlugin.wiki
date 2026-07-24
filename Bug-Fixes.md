# Bug fixes

Description of the bug fix feature.

## TOC

- [Fix NPC faces](#fix-npc-faces)
- [Fix character editor](#fix-character-editor)
- [Fix portrait](#fix-portrait)
- [Fix animation override](#fix-animation-override)
- [Fix idle animation](#fix-idle-animation)
- [Fix spawning of unique characters](#fix-spawning-of-unique-characters)
- [Fix unloading of unique characters](#fix-unloading-of-unique-characters)
- [Fix importing of unique prisoners](#fix-importing-of-unique-prisoners)
- [Fix the unique leader for the Town Raid event](#fix-the-unique-leader-for-the-town-raid-event)
- [Fix melee combat XP](#fix-melee-combat-xp)
- [Fix lockpicking XP](#fix-lockpicking-xp)
- [Fix unarmed damage bonus](#fix-unarmed-damage-bonus)
- [Fix stat name display](#fix-stat-name-display)
- [Fix the prosthetic leg movement animation](#fix-the-prosthetic-leg-movement-animation)
- [Fix pet recovery speed](#fix-pet-recovery-speed)
- [Fix order of HP bar](#fix-order-of-hp-bar)
- [Fix the injury calculation](#fix-the-injury-calculation)
- [Fix the blood when spawning](#fix-the-blood-when-spawning)
- [Fix Animal age](#fix-animal-age)
- [Fix global damage multiplier for Crossbow](#fix-global-damage-multiplier-for-crossbow)
- [Fix item becoming stolen goods from player bug](#fix-item-becoming-stolen-goods-from-player-bug)
- [Fix housemates inventory refresh](#fix-housemates-inventory-refresh)
- [Fix blueprint texture](#fix-blueprint-texture)
- [Enable player involvement](#enable-player-involvement)
- [Enable Navigation Mesh cache](#enable-navigation-mesh-cache)
- [Fix town override](#fix-town-override)
- [Fix display for distant towns](#fix-display-for-distant-towns)
- [Enable duplicate research on building improvements](#enable-duplicate-research-on-building-improvements)
- [Fix crossbow locker](#fix-crossbow-locker)
- [Fix calculation of athletics effect](#fix-calculation-of-athletics-effect)
- [Fix research and crafting queue sizes](#fix-research-and-crafting-queue-sizes)
- [Fix peeler machine](#fix-peeler-machine)
- [Fix UtilityT::getResourceFilePath](#fix-utilitytgetresourcefilepath)
- [Fix item stealing checks in tasks](#fix-item-stealing-checks-in-tasks)
- [Enable crash prevention](#enable-crash-prevention)


## Fix NPC faces
Fixed the following three issues related to NPC faces:
* NPCs with different appearances set display the same facial features
* “num morph” does not function as a face pattern, and all values become 0
* Shek's `shaved` setting does not work, causing horns to appear long

## Fix character editor
Fixed an issue where hair would be hidden in the character editor window when equipping headgear that doesn't hide hair.

## Fix portrait
Fixed the following two issues related to portraits.:
* The values for `Neck position` and `Shoulder set` are swapped, causing incorrect posture rendering
* The idle stance added or overridden in the mod's custom skeleton file isn't applied to the portrait

## Fix animation override
Fixes an issue where animations can't be overridden correctly.

## Fix idle animation
Fixes an issue where the idle animation shakes while carrying a character.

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

> [!IMPORTANT]
> This function requires a unique prisoner to be in their spawn location. It won't work on save data where the unique prisoner has been disappeared.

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
The `exp gain multiplier` affects to lockpicking XP.

## Fix unarmed damage bonus
The `Unarmed Damage Bonus` affects martial arts damage.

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

## Fix Animal age
Fixes an issue where animals with an age of exactly 1.1 are displayed as `Adult` instead of `Elder`.

## Fix global damage multiplier for Crossbow
Fixed an issue where the “global damage multiplier” significantly affected crossbows.

## Fix item becoming stolen goods from player bug
Fixed an issue where taking items out of a backpack placed on the ground would half their sale price.

## Fix housemates inventory refresh
Fixed an issue where items and money in buildings occupied by multiple units (such as the bar in Waystation) would not refresh.

For save data already affected by this bug, loading the building and then saving and reloading will fix it.

## Fix blueprint texture
Fixed an issue where there was no way to apply textures to blueprints placed on the ground.

For details, see the Modder feature.

## Enable player involvement
Fixed a bug where the player involvement flag in World State was not functioning properly.

For details, see the Modder feature.

## Enable Navigation Mesh cache
Fixed an issue where .hkt files were not saved to the save data or temporary area (such as _current1).
Applying this fix reduces zone load times and prevents falling through walls on load.

> [!NOTE]
> If you have the Kenshi CTD fix patch installed, which implements a similar fix, this feature will be automatically disabled.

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

> [!NOTE]
> Since many players are likely exploiting the lack of restrictions, the default setting is now disabled.

## Fix calculation of athletics effect
Fixed an issue where equipping headgear, armor, or shirts would disable the backpack bonus.

## Fix research and crafting queue sizes
Fixed an issue where the queue became smaller starting from version 1.0.60.

The queue height will now vary based on the screen height, not the font size.
- FHD (1920x1080): 28px
- WQHD (2560x1440): 37px
- 4K (3840x2160): 56px

> [!NOTE]
> It is disabled by default. It is recommended to enable it for environments with a 4K monitor or a font size less than 4.

## Fix peeler machine
Fixes an issue where characters could no longer be released from the peeler machine.

## Fix UtilityT::getResourceFilePath
Change the search path priority for `UtilityT::getResourceFilePath` to match that of the OGRE resource manager.

## Fix item stealing checks in tasks
Fixed an issue where characters assigned tasks such as crafting armor in town would steal items that had been dropped.

## Enable crash prevention
Currently prevents the following crashes:

- Logging when distant town meshes are missing

  Logging when meshes are missing can occasionally cause crashes due to thread contention. Previously, this situation only occurred due to mod bugs, but the implementation of the Distant Towns system caused frequent logging, significantly increasing the risk.

  Enabling this function excludes distant town meshes from logging.

- Removal of severed limbs

- Prospecting with a character who has a negative Science skill
