# Features


## Fix NPC faces
The following three issues related to NPC faces will be fixed:
* NPCs with different appearances set display the same facial features
* “num morph” does not function as a face pattern, and all values become 0
* Shek's “shaved” setting does not work, causing horns to appear long

## Fix hair display in the character editor
Fixed an issue where hair would be hidden in the character editor window when equipping headgear that doesn't hide hair.

## Fix portrait
The following two issues related to portraits have been fixed:
* The values for “Neck position” and “Shoulder set” are swapped, causing incorrect posture rendering
* The idle stance added or overridden in the mod's custom skeleton file isn't applied to the portrait

## Fix animation override
Fixes an issue where animations can't be overridden correctly.

## Fix spawning of unique characters
Fixed an issue where unique characters couldn't reappear and went missing under the following conditions:
* When the town's state changes
* When squads regenerate due to a decrease in squad size and town population

## Fix unloading of unique characters
The following two issues have been fixed:
* Unique characters participating in raids teleporting back to their starting location

  This behavior is intended for unique characters who successfully escape to return to their original lives. It has been modified to exclude them during raids or escort contracts.

* Prisoners/bounty targets being transported by player characters occasionally disappearing in a deceased state when outside the camera's range
