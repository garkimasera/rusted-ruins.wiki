## Version 0.6.0

### Control by mouse

You can move the player character by clicking near tiles, and Ctrl + left click to shoot with ranged weapons, Shift + left click to use tools.

Right click to open the action menu. You can use stairs, or other map entering, exiting actions through the action menu.

![action menu](wiki/images/v0.6.0-01.png)

Sidebar is introduced to open windows.

Scrollbar UI is introduced to ItemWindow for mouse.

![item window](wiki/images/v0.6.0-02.png)

### Tools

2 new tools are added.

building-hammer - Builds wooden wall by consuming planks.

lumberjack-axe - Chops trees and get planks.

There is no way to get these tools except debug command. To use the debug command, press F12 and type `genitem item-id".


You can use these to tools by Shift + left click after equipping.

![using lumberjack-axe](wiki/images/v0.6.0-03.png)

### Deed

deed-of-land is an special item to build your home in the region map. In this version, debug command is needed to get deed-of-land, and built home is empty. More game features are planned for this home system, and this item will be usable in the future version.

### Other changes

* Add harvestable items (Trees)
* Changed town map
* Text fixes
* Dependencies update

## Version 0.5.0

* Magic devices
* HP regeneration
* Use attributes of equipment when calculating damage
* Help window
* Migration of l10n system to Fluent
* Debug command

## Version 0.4.0

* Basic instruction at game start
* Introduce hit & miss to combat system
* Improve ItemWindow UI
* Item creation and recipe system
* Cooking
* Reimplement turn loop
* Reimplement Time

## Version 0.3.0

* Add id-idx table to save data
* Save data is in multiple files in one directory
* Basic quests
* Improve window tab display
* Migration to Rust 2018
* Reimplement ListWidget

## Version 0.2.0

* Use NonZeroU32 for Object index
* Reduce size of map save data
* Use serde_cbor for pak file format

## Version 0.1.0

* Fundamental gameplay
* Save & Load
* Improved skill list UI

