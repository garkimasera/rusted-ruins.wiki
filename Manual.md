# Rusted Ruins Manual

## Table of contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [How to start](#how-to-start)
- [Player character creation](#player-character-creation)
  - [Class](#class)
  - [Trait](#trait)
  - [Name input](#name-input)
- [How to operate](#how-to-operate)
- [Character](#character)
  - [Basic attributes](#basic-attributes)
  - [Skill](#skill)
- [Item](#item)
- [Creation](#creation)
- [Collecting materials](#collecting-materials)
  - [Wood cutting](#wood-cutting)
  - [Mining](#mining)
- [Ability](#ability)
  - [Module](#module)
- [Town](#town)
  - [Quest](#quest)
- [Home](#home)
  - [Building](#building)
  - [Agriculture](#agriculture)
- [Debug command](#debug-command)
  - [Item generation](#item-generation)
  - [Print list of object id](#print-list-of-object-id)
  - [Skill lerning](#skill-lerning)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## How to start

Download precompiled packages from [Github Release](https://github.com/garkimasera/rusted-ruins/releases), or compile source code as described at [How to build and try](https://github.com/garkimasera/rusted-ruins#how-to-build-and-try).

## Player character creation

After choosing "New Game", need to create a new player character(PC).

### Class

Class influences a character's attributes, skill bonuses, and initial equipments.

### Trait

Trait influences a character's attributes. Choose traits so that the remaining point equals zero.

### Name input

Input your player name, and select start button after confirming the PC's status.

## How to operate

Basic operation

[[/images/4a56abf8.png]]

Some additional actions are available by right click on a tile and opening a menu.

- Moving at map border
- Using stairs
- View information of NPCs that are scanned

[[/images/4a5fb999.png]]

## Character

### Basic attributes

[[images/9dfb8b76.png]]

- Lv: Character's level that increases by raising skill levels.
- HP: Keep above 1.
- MP: Need to use some abilities.
- SP: Consumed by most actions. Increased by eating foods.
- STR: Strength. Influences the power of melee attacks.
- VIT: Vitality. Influences the quantity of HP regeneration.
- DEX: Dexterity. Influences the power of ranged attacks.
- INT: Intelligence. Influences the effect of some abilities.
- WIL: Willness. Influences the quantity of MP regeneration, and the effect of some abilities.
- CHA: Charisma. Influences the effect of some abilities.
- SPD: Speed. Influences the frequency of your turn.

- Carry/Travel speed: Influences speed in region maps.

### Skill

Skill levels are used for many player's actions. A PC will get exp by related actions.

[[images/d82c802c.png]]

- Bare hands: Used to calculate attack power by bare hands.
- Carrying: Used to calculate the limit weight to carry.
- Defence: Influences the power of defence.
- Endurance: Influences the maximum HP.
- Evasion: Influences the power of evasion.
- Conceal: Influences the probability that enemy NPCs find out the character.
- Detection: Influences the probability that the character finds out other NPCs.
- Weapon Skills (Sword,Whip,..): Influences the weapon's attack/hit power.
- Throwing: Influences the attack power of thrown items.
- Creation Skills(Art, Craft, Cooking): Needed to execute recipes.

## Item

[[images/29cbd56d.png]]

Below actions are available in the item window.

- List: Show information of an item.
- Drop: Drops an item to the ground.
- Throw: Gives damage to other NPCs. Some items like grenade have special effect when thrown.
- Drink: Drinks a potion item.
- Eat: Eats a food item, and recovers SP.
- Use: Uses special items.
- Release: Releases the power of magic devices.
- Read: Reads contents of books, or learning new recipe. 
- Open: Opens a container item.

[[images/c035c2f4.png]]

Additional actions are avaiable from menu by right clicking.

- Information: Shows information of the item.
- Drop all: Drops all selected item.
- Register as shortcut: Registers the selected action as a shortcut.

## Creation

[[images/a0ea713b.png]]

In the creation window, item creation is available from recipes. You can learn new recipe by reading books if plyaer has enough skill level. Most recipes needs specific facility to execute. For example, stove or camp fire is needed to make "boiled potato."

## Collecting materials

To collect materials needed for creation and building, you can pick up items on the ground or use tools.

### Wood cutting

Your PC starts wood cutting bys shift+left clicking to a tree when equipping "woodcutter's axe." A few turns later, gets some woods.

### Mining

[[images/d58e69d9.png]]

In cave dungeons, there are walls that contains mineral veins. you can mine by shift+left clicking when equipping "pickaxe" to get ore. Many clicking may be needed to destroy hard walls.

## Ability

[[images/db6aa54f.png]]

Abilities are special actions that comsumes MP. Related skill and equipping weapons or armors that related ability modules are attached to is needed to use abilities.

### Module

Modules can attach to equipment item's slots, and give special effects to the items. New slot can be installed in smiths. "Module inserter" is placed in smith, and use it to attach module items to slots.

[[images/d0fd83ec.png]]

There are two slot types, ability slot and extend slot. An ability module item can be attached to a ability slot. Equipments with ability module enables characters to use the related abilities if they have enough skill level. For example, if a PC has "fire" skill, and equips a weapon with "ability module heat", you can use "fire arrow" ability.

## Town

Towns are generated in the region map. Shopping, undertaking quests, and other activities are available.

### Quest

[[images/82908ae4.png]]

You can receive quests by talking to an informants in a town. Received quests can be viewed in the quests tab of the Information Window.

## Home

If you get a "deed of land," you can build your home by reading it in a region map. It functions as player's base. Storing items, building, and agriculture are available.

### Building

[[images/284a6e89.png]]

Your PC needs to equip "building hammer" to start building. If you have enough materials, you can build walls or tiles by ctrl + left clicking adjacent tiles.

[[images/bb0d9d48.png]]


You can select building by choosing "Select building" menu item that is displayed when clicking tool icon of building hammer on the toolbar.

### Agriculture

[[images/3624c6ac.png]]

Fertilizer and seeds are needed for agriculture. You can place a farm tile using fertilizer, and plant seed on the farm tile. Planted crops will become harvestable after a certain time.

[[images/6a018cf7.png]]

Fertilizer and seeds are sold in a certain store.

## Debug command

Pressing the F12 key displays the debug command input window.

### Item generation

Generates an item on ground. The default number of the generated item is 1.

```
genitem object_id_of_item [n]
```

### Print list of object id

Prints the list of object id to stderr.
For example, enter the following to print the list of items.

```
print_ids item
```

### Skill lerning

Your PC learns new skill. The default skill level is 1.

```
learn_skill skill_kind [skill_level]
```
