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
Even inside the save file those values do not have a dedicated section. But they are important since _they_ control where the player continues a chapter from (or starts it from in case of Collectible Mode). There is no reason to have them as textboxes, I've  just been lazy to collect data for a combobox :)

### Checkpoint name
**Accepted values:** String (combobox)

Choosing another value within the same subcontext causes the game to start from that checkpoint. When used in combination with the other three values edited accordingly, it causes Sean to fall through the floor most likely because the level/package does not get loaded (and right now there is no way to add new levels, only edit existing ones).

### Map name
**Accepted values:** String

The relative path (inside the game files) of the map to load for the current subcontext. If changed without changing the other two values, it will most likely cause a crash.

### Subcontext ID
**Accepted values:** String

The ID of the subcontext to load. If changed without changing the other two values, it will most likely cause a crash.

### Subcontext Path
**Accepted values:** String

The relative path of the subcontext to load. If changed without changing the other two values, it will most likely cause a crash.

### Save time
**Accepted values:** A date and time from January 1, 1753 to December 31, 9998.

The timestamp of the save. Note that while the game also stores the time, only the date is shown at the save selection screen.

(TBC)
