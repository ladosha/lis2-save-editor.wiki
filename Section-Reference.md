# General
The General tab contains sections responsible for storing save metadata, as well as sections which do not have a dedicated tab.

## Header
The header stores the info about the player's progress that is shown at the save selection screen. Editing this section does not affect the game progress itself in any way. Also note that the header section is only present in LIS 2.

### Episode Name
**Accepted values:** String (combobox)

The episode name that is shown after the colon (:) in the first line of the header info.

### Episode Number
**Accepted values:** Integer (1-5)

The episode name that is shown right before the colon (:) in the first line of the header info. Trying values that are not single digits causes weird behaviour.

### Subcontext name
Accepted values: String (combobox)

Also known as a "chapter", this is the second line of the header info.

### Checkpoint name
Accepted values: String (combobox)

Added after the release of Episode 2 and seemingly not displayed in the header info. It's probably just used for some internal reference.

### Game started
Accepted values: Boolean (yes/no)

I have never seen this be "true" for any state of the save game. Setting it to true also doesn't seem to make any difference. Feel free to test and report if you notice anything.

## No section
Even inside the save file those values do not have a dedicated section. But they are important since _they_ control where the player continues a chapter from. There is no reason to have them as textboxes, I've  just been lazy to collect data for a combobox :)

### Checkpoint name
**Accepted values:** String (combobox)

Choosing another value within the same subcontext causes the game to start from that checkpoint. When used in combination with the other two values (Subcontext ID and Subcontext Path) edited accordingly, it causes Sean to fall through the floor most likely because the level/package does not get loaded (and right now there is no way to add new levels, only edit existing ones).

Changing this value in a non-current checkpoint to anything other than the default ***StartSubContext_SIH*** causes the checkpoint to disappear from the ones available for Collectible mode.

### Map name
**Accepted values:** String

The relative path (inside the game files) of the map to load for the current subcontext. If changed without changing the other two values, it will most likely cause a crash.

### Subcontext ID
**Accepted values:** String

The ID of the subcontext to load. If changed without changing the path, it will most likely cause a crash.

### Subcontext Path
**Accepted values:** String

The relative path of the subcontext to load. If changed without changing the ID, it will most likely cause a crash.

### Save time
**Accepted values:** A date and time from January 1, 1753 to December 31, 9998.

The timestamp of the save. Note that while the game also stores the time, only the date is shown at the save selection screen.

## Player
This sections contains values for the player's position in the world and also some toggles. Changing them does not see to affect the game in any way, most likely they get overridden on checkpoint start.

### Rotation
**Accepted values:** Float

The X, Y and Z rotation of the player's spawn point.

### Translation
**Accepted values:** Float

The X, Y and Z coordinates of the player's spawn point.

### Scale
**Accepted values:** Float

The X, Y and Z scale of the player (maybe?)

### Displacement mode
**Accepted values:** String (combobox)

Supposedly affects the algorithm which transcribes the stored coordinates into real ones. So far not confirmed to be affecting anything.

### Diary locked
Accepted values: Boolean (yes/no)

Disables the Tab key. The only thing in this section that makes any difference.

### Inner voice paused
Accepted values: Boolean (yes/no)

Supposedly disables/pauses Sean's inner thoughts.

### Distance cues paused
Added in: Episode 2 version<br>
Accepted values: Boolean (yes/no)

Supposedly pauses the voice lines of characters when the player is far away.

### Coordinates are valid
Added in: Episode 2 version<br>
Accepted values: Boolean (yes/no)

When the translation coordinates for Daniel worked, his starting position was different with this being on and off. Expected to provide the same effect if the player's coordinates ever work.

## Daniel
Contains info about Daniel's position in the world, and some parameters of his AI. 

### Rotation
**Accepted values:** Float

The X, Y and Z rotation of Daniel's spawn point.

### Translation
**Accepted values:** Float

The X, Y and Z coordinates of Daniel's spawn point. Unlike the player, this time the coordinates actually work.

### Scale
**Accepted values:** Float

The X, Y and Z scale of Daniel's model (maybe?)

### AI State
**Accepted values:** String (combobox)

The state of Daniel's AI relative to his current companion. The amount of spotted difference between the values is too little to be considered significant.

### Point of interest
**Accepted values:** String (combobox)

The object on the map which Daniel is currently trying to approach. It is possible that this is used just as a reference.

### AI Preset
**Accepted values:** String (combobox)

Mostly affects the distance between Daniel and his companion. Could just be used as a reference.

## AI Calling
Controls the AI calling function (Q key) in Life is Strange 2. Inside the executable, there are possible hints at several people being callable companions, but so far only Daniel is confirmed to be callable.

### Enable calling (global)
Accepted values: Boolean (yes/no)

Enables or disables the calling function for the checkpoint.

### Is focus fail necessary to call
Accepted values: Boolean (yes/no)

Toggles whether Sean needs to lose Daniel in order to be able to call him.

### Delay between calls
Accepted values: Float

Specifies how many seconds should pass after a call before Sean can shout again.

## Seen subcontexts on map
A list of chapter checkboxes. Having a value set to True causes three exclamation marks to appear near the chapter's name on the map.

## Tutorial status
Indicates the completion(?) of inventory page tutorials. Doesn't seem to affect gameplay in any way.

## Episode completion
Indicates the completion of the game's episodes. This is purely for statistics and does not affect gameplay.

## Captain Spirit import
**Added in: ** Episode 2 version

Contains metadata about the imported save from Captain Spirit.

### Save time
**Accepted values:** A date and time from January 1, 1753 to December 31, 9998.

The timestamp of the Captain Spirit save. I haven't found if this is displayed anywhere in the game.

### Last asked popup time
**Accepted values:** A date and time from January 1, 1753 to December 31, 9998.

The function of this is unknown. Every save I have come across so far contains the date 01.01.01 which is out of C#'s accepted dates. So I've disabled it. Please message me if it's not greyed out in your save.

# Inventory
The Inventory tab contains info about the player's (and since LIS2 E2 also Daniel's) inventory items. A character's inventory is divided into three sections:

* **Inventory** - The "instant inventory" accessible by pressing **I** on PC.
* **Backpack** - The contents of the backpack, accessed by pressing Tab.
* **Pockets** - The contents of the framed section in the backpack.

The inventory tables in the editor have the following columns:

* **Name** - The internal name of the item. Not editable.
* **Active** - A boolean indicating whether the info about the item is _present in the save file_ or not. Similar columns also exist in other tables. This was done to allow adding and removing info that was not originally in the file.
* **Quantity** - The quantity of the item. It is not displayed in any way in the interface, probably because all items so far have had a quantity of 1.
* **Is new** - A boolean indicating whether an item has been inspected. The value of False causes three exclamation marks to appear near the item.