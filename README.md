# D&D 5E All-in-One App

## Introduction

This is a personal passion project created by me in 2012 for my D&D sessions to help automate and track some of the more tedious aspects of combat to keep the game running at a faster pace. Over the years, I have added an enormous number of features beyond just combat functionality, and I continue to use it on a weekly basis to this day. The app has been built and optimized around my own personal use, prioritizing very fast inputting and executing of commands. As such, this app does not have a UI, and instead operates like a console, executing commands the user inputs via keyboard. It was also designed with remote play in mind as my group has been playing exclusively online for years.

## Main Features

- run combat [Details](#running-combat)
- save between sessions [Details](#saving-and-restoring-encounters)
- all data stored in csv files [Details](#data-files)
- generate random encounters [Details](#generating-a-random-encounter)
- generate random loot [Details](#random-loot-generation)
- player functions [Details](#using-the-app-as-a-player)
- bookmarks [Details](#opening-a-bookmark)
- random misc tables [Details](#rolling-on-custom-random-tables)
- casino games [Details](#casino-games)
- documentation [Details](#documentation)

## Running Combat

### Saving and Restoring Encounters

After every action, all relevant encounter data automatically is saved to the file 'Encounter.json'. If the app is closed during an encounter, the [load command](#load), can be used to restore the encounter to its previously saved state. This means all actors with any effects, statuses, conditions, and damage will be restored as well as the turn order, and whose turn it current is.

## Data Files

There are 11 .csv files described below that provide the app with various data that can be easily edited outside of the app:
- [**Player Data.csv**](#player-data): all data pertaining to DM's player characters
- [**Creature Data.csv**](#creature-data): all data pertaining to creatures and monsters
- [**Character Data.csv**](#character-data): all data pertaining to personal player characters
- [**Ability Data.csv**](#ability-data): all data pertaining to spells and various other monster and player abilities
- [**Lair Data.csv**](#lair-data): all data pertaining to monsters' lairs and their abilities
- [**Bookmark Data.csv**](#bookmark-data): all data pertaining to bookmarks
- [**Spell List Data.csv**](#spell-list-data): all data pertaining to which classes  and subclasses have access to which spells
- [**Class Data.csv**](#class-data): a large list of tables used for randomization
- [**Armor Data.csv**](#armor-data): all data pertaining to every equippable armor
- [**Weapon Data.csv**](#weapon-data): all data pertaining to every equippable weapon
- [**Loot Data.csv**](#loot-data): all data pertaining to random loot drops

Each data file's section contains an overview of how its data is used in the app as well as what data is contained within the file. In all cases, the first row of the file must be the header and the header must contain every required data field as specified in the file's details section; however, these fields can be defined in any order.

### Player Data

Player Data contains all information the app needs about the player characters. This data is primarily used to run combat encounters but also to set the party's average level for [loot generation](#random-loot-generation) and balancing [random encounters](#generating-a-random-encounter). These are the fields required to be defined:
- **Name**: The name of the player. It is advised to abbreviate the name as it will need to be typed every time the player is targeted by an attack or ability.
- **Level**: The player's level, used to determine the party's average level and damage of cantrips.
- **Size**: The player's size category, used for abilities that have size restrictments. Most players will be 'medium' or 'small' sized.
- **Type**: The player's types and subtypes. Most players will be 'humanoid' and have a subtype such as 'elf' or 'human'.
- **Move**: The player's movespeeds in feet. Most players will have only a 30ft ground speed, but all speeds can be listed in the order of ground->fly->climb->swim->burrow with a 0 indicating they do not have a speed of that type.  
- **AC**: The player's armor class, used to determine if an attack hits them.
- **Immunties**: The player's immunities. If damage of a type listed in a player's immunities would be dealt, it will deal no damage instead. Also, it is used to prevent conditions from being dealt or specific ability names.
- **Vulnerabilities**: The player's vulnerabilities. If damage of a type listed in a player's vulnerabilities would be dealt, it will deal double damage instead.
- **Resistances**: The player's resistances. If damage of a type listed in a player's resistances would be dealt, it will deal half damage instead.
- **Atk**: The bonus to attack rolls that should be added for each of the player's attacks, used for the [melee](#melee) and [ranged](#ranged) attack commands. If the players are adding their own bonuses, simply list the bonus as 0.
- **Damage**: The amount of damage that should be dealt for each of a player's attacks. After an attack hits, the damage dice will be displayed as a reminder of what should be rolled for damage. 
- **On Hit Abilities**: Any abilities that should automatically be applied once an attack hits. Different abilities can be defined for each attack, and the ability's types can be defined in "Misc" using [oh](#oh).
- **Weapon Types**: The damage types of the weapon being used for the attack. If the attack is from a magical weapon, simply add 'magic' to its other damage types.
- **Spell DC**: The player's spell DC, used to determine the DC of any spells cast with undefined DCs. 
- **Use Abilities**: Any spells or abilities the player can utilize, used with the [use command](#use). The data for these abilities is pulled from [Ability Data](#ability-data) by default, but any part of its data can be overwritten here.
- **Advantages**: Any roll types that the player should have advantage on. This could be any skills checks, saving throws, abilities matching this type, or even any saving throws against magical abilities in general. 
- **Disadvantages**: Any roll types that the player should have disadvantage on. This could be any skills checks, saving throws, abilities matching this type, or even any saving throws against magical abilities in general.
- **Misc**: Any of the player's feats or other passive abilities. These can have a variety of effects, and a comprehensive list is available [here](#misc-data).

### Creature Data

Creature Data contains all information the app needs about opposing creatures and monsters. This data is primarily used to run combat encounters but also to [generate random encounters](#generating-a-random-encounter). This data can also be filtered using the [find command](#find). Many of the same data fields from Player Data are required to be defined here, as well as a few extra:
- **Name**: The name of the creature.
- **Size**: The creature's size category, used for abilities that have size restrictments.
- **Type**: The creature's types and subtypes.
- **Move**: The creature's movespeeds in feet. All speeds can be listed in the order of ground->fly->climb->swim->burrow with a 0 indicating they do not have a speed of that type.
- **AC**: The creature's armor class, used to determine if an attack hits them.
- **HP**: The creature's hit points, can be given as a dice calculation, which will be rolled when the creature is loaded, or a static number
- **Init**: The creature's bonus to initiative rolls.
- **Str Save**: The creature's bonus to strength saving throws.
- **Dex Save**: The creature's bonus to dexterity saving throws.
- **Con Save**: The creature's bonus to constitution saving throws.
- **Int Save**: The creature's bonus to intelligence saving throws.
- **Wis Save**: The creature's bonus to wisdom saving throws.
- **Cha Save**: The creature's bonus to charisma saving throws.
- **Immunties**: The creature's immunities. If damage of a type listed in a creature's immunities would be dealt, it will deal no damage instead. Also, it is used to prevent conditions from being dealt or specific ability names.
- **Vulnerabilities**: The creature's vulnerabilities. If damage of a type listed in a creature's vulnerabilities would be dealt, it will deal double damage instead.
- **Resistances**: The creature's resistances. If damage of a type listed in a creature's resistances would be dealt, it will deal half damage instead.
- **CR**: The creature's Challenge Rating, used to balance [random encounters](#generating-a-random-encounter).
- **Atk**: The bonus to attack rolls that should be added for each of the creature's attacks, used for the [melee](#melee) and [ranged](#ranged) attack commands.
- **Damage**: The amount of damage that should be dealt for each of a creature's attacks.
- **On Hit Abilities**: Any abilities that should automatically be applied once an attack hits. Different abilities can be defined for each attack, and the ability's types can be defined in "Misc" using [oh](#oh).
- **Weapon Types**: The damage types of the weapon being used for the attack. If the attack is from a magical weapon, simply add 'magic' to its other damage types.
- **Spell Atk**: The creature's bonus to spell attack rolls, used for any spells that require an attack.
- **Spell DC**: The creature's spell DC, used to determine the DC of any spells cast with undefined DCs. 
- **Use Abilities**: Any spells or abilities the creature can utilize, used with the [use command](#use). The data for these abilities is pulled from [Ability Data](#ability-data) by default, but any part of its data can be overwritten here.
- **Abilities Info**: The string of text that will be displayed when using the [abilities command](#abilities) giving an overview of all abilities the creature has. 
- **Advantages**: Any roll types that the creature should have advantage on. This could be any skills checks, saving throws, abilities matching this type, or even any saving throws against magical abilities in general. 
- **Disadvantages**: Any roll types that the creature should have disadvantage on. This could be any skills checks, saving throws, abilities matching this type, or even any saving throws against magical abilities in general.
- **Misc**: Any of the creature's feats or other passive abilities. These can have a variety of effects, and a comprehensive list is available [here](#misc-data).
- **Environments**: A list of every environment the creature can be found in, used for the [encounter command](#encounter).

### Character Data

Character Data contains all information the app needs about the user's own personal characters when [using the app as a player](#using-the-app-as-a-player). A druid's wildshape forms or specific summons can also be placed here. Many of the same data fields as those found in [Player Data](#player-data) and [Creature Data](#creature-data) are required to be defined here, as well as a few extra:
- **Name**: The name of the character.
- **Level/CR**: The character's level if they are a player character, or challenge rating if they are a wildshape form or summon.
- **Size**: The character's size category, used for abilities that have size restrictments.
- **HP**: The character's hit points, can be given as a dice calculation for summons which will be rolled when it is summoned.
- **HD**: The size of the character's hit dice. For example, a fighter has an HD of 10 because their hit die is a d10.
- **Move**: The character's movespeeds in feet. All speeds can be listed in the order of ground->fly->climb->swim->burrow with a 0 indicating they do not have a speed of that type.
- **Prof Bonus**: The character's proficiency bonus.
- **Proficiencies**: A list of the character's proficiencies such as skills and saving throws.
- **Expertise**: A list of the character's expertises, typically just skills, meaning rolls which should add the proficiency bonus twice
- **Str**: The character's bonus to strength, used for strength checks and saving throws
- **Dex**: The character's bonus to dexterity checks and saving throws.
- **Con**: The character's bonus to constitution checks and saving throws.
- **Int**: The character's bonus to intelligence checks and saving throws.
- **Wis**: The character's bonus to wisdom checks and saving throws.
- **Cha**: The character's bonus to charisma checks and saving throws.
- **Atk**: The bonus to attack rolls that should be added for each of the character's attacks, used for the [melee](#melee) and [ranged](#ranged) attack commands.
- **Damage**: The amount of damage that should be dealt for each of a character's attacks.
- **On Hit Abilities**: Any abilities that should automatically be applied once an attack hits. Different abilities can be defined for each attack, and the ability's types can be defined in "Misc" using [oh](#oh)
- **Weapon Types**: The damage types of the weapon being used for the attack. If the attack is from a magical weapon, simply add 'magic' to its other damage types.
- **Spell Atk**: The character's bonus to spell attack rolls, used for any spells that require an attack.
- **Spell DC**: The character's spell DC, used to determine the DC of any spells cast with undefined DCs. 
- **Use Abilities**: Any spells or abilities the character can utilize, used with the [use command](#use). The data for these abilities is pulled from [Ability Data](#ability-data) by default, but any part of its data can be overwritten here.
- **Advantages**: Any roll types that the character should have advantage on. This could be any skills checks, saving throws, abilities matching this type, or even any saving throws against magical abilities in general. 
- **Disadvantages**: Any roll types that the character should have disadvantage on. This could be any skills checks, saving throws, abilities matching this type, or even any saving throws against magical abilities in general.
- **Misc**: Any of the character's feats or other passive abilities. These can have a variety of effects, and a comprehensive list is available [here](#misc-data).

### Ability Data

Ability Data contains all information the app needs about an ability. Abilties can be defined in a player or creature's "Use Abilities" field to be used with the [use command](#use). Any field from this file can be overwritten when defining the ability. These are the fields required to be defined:
- **Name**: The name of the ability.
- **Base Level**: The spell's level if it is a spell, 0 if it is a cantrip, -1 if it is a magical ability, or -2 if it is a non-magical ability.
- **Use Turn?**: Whether using the ability should advance to the next actor's turn, 'yes' or 'no'.
- **Duration**: How long the ability's effect will last in rounds if it has one, -1 for infinite duration, actorstart/actorend/targetstart/targetend are also valid durations for effects that last until the start of the actor's next turn, end of the actor's next turn, start of the target's next turn or end of the target's next turn, respectively.
- **Concentration?**: Whether the ability requires concentration, 'yes' or 'no'.
- **Attack**: The type of spell attack that must be made to land the ability if any, could be 'melee' or 'ranged' or blank if no spell attack is required.
- **Save**: The type of saving throw that must be made to resist the ability's effects if any. 'str', 'dex', 'con', 'int', 'wis', or 'cha'.
- **Save Result**: How the result of the saving throw will affect the ability's actions. If 'negates', the ability fails or executes the secondary actions. If 'half', the ability deals half damage with any damaging actions. If 'none', the ability will still function as normal (this is useful for defining a saving throw type that triggers on a later turn instead of immediately when the ability is used).
- **Static Damage?**: Whether the ability should deal the same amount of damage to every target, 'yes' or 'no'. Typically 'yes', except for spells like magic missile, scorching ray, and eldritch blast that can target the same enemies multiple times or multiple unique enemies.
- **Trigger Duration**: If set to a number other than 0, defines the number of rounds during which this ability can be re-used with the [trigger command](#trigger). Useful for spells like spirit guardians that will likely trigger multiple times per cast. -1 sets it to an unlimited duration.
- **Target Type Mods**: Defines if certain creature types should have advantage on saves, disadvantages on saves, be immune from the ability, or be the only type that can be affected by the ability.
- **Type**: The type of the ability, which is referenced when deciding if a target is immune or should have advantage or disadvantage on the saving throw of the ability.
- **Actions**: The actions define what effects occur on the target of the ability. It could be any number of things from damage to applying a debuff, or applying a status condition. Each of the ability actions are described [here](#ability-actions)
- **Scaled Actions**: Similar to "Actions", but these are executed instead when a spell is cast above its base level. Adding '+lvldX' makes it so the spell will add an X die for each level above its base level that the spell is cast, which is the most common usage.
- **Targets**: The number of targets or area the ability affects, only displayed with the [spell command](#spell) for reference and is not enforced by the app.
- **Range**: The range of the ability, only displayed with the [spell command](#spell) for reference and is not enforced by the app.
- **Target On Cast?**: If the ability has a trigger duration, states whether the ability have targets on the initial use, only displayed with the [spell command](#spell) for reference and is not enforced by the app.
- **When To Trigger**: For abilities with a trigger duration, gives a brief description of when the ability should be triggered, only displayed with the [spell command](#spell) for reference and is not enforced by the app.

### Lair Data

Lair Data contains all information the app needs about a creature's lair if it has one. To declare that a creature has a lair, give the misc stat [lair](#lair) in Creature Data, then define the lair in Lair Data using the creature's name as the lair owner. When a creature with a lair is added to an enocunter, the user can optionally add the lair, which will add the lair at initiative 20 with all of its appropriate abiities which can be executed with the [use command](#use). These are the fields required to be defined:
- **Owner**: The creature this lair belongs to.
- **CR Mod**: The change in challenge rating that should occur to the owner when this lair is active.
- **Abilities Info**: - The string of text that will be displayed when using the [abilities command](#abilities) giving an overview of all abilities the lair has.
- **Use Abilities**: Any spells or abilities the lair can utilize, used with the [use command](#use). The data for these abilities is pulled from [Ability Data](#ability-data) by default, but any part of its data can be overwritten here.
- **Regional Effects**: A description of the regional effects cause by the lair, which will be displayed when the lair is created. Does not provide any function within the app.

### Bookmark Data

Bookmark Data contains all information the app needs to [open a bookmark](#opening-a-bookmark) with the [open command](#open). These are the fields required to be defined:
- **Page**: The page number of the bookmark.
- **Name**: The name of the bookmark.
- **Type**: The type of the bookmark such as spell, creature, or feat.
- **File**: The abbreviation of the sourcebook where the bookmark is found, such as 'phb' for 'Player's Hanbook' or 'mm' for 'Monster Manual'.
- **Extra**: Any extra tags associated with the bookmark that can be used to help search for it such as spell school for spells or item rarity for items.

### Spell List Data

Spell List Data contains all information the app needs to display which classes and subclasses have access to a spell with the [spell command](#spell) and to display spell lists for a given class or subclass using the [spelllist command](#spelllist). These are the fields required to be defined:
**Class**: The class, subclass, or feat required to gain access to the spells. All subclasses should be enclosed in parenthesis after their class so a Trickery Domain cleric should have "cleric (trickery)" written in this field.
**Level 0**: A list of all cantrips this class can cast if any.
**Level 1**: A list of all 1st level spells this class can cast if any.
**Level 2**: A list of all 2nd level spells this class can cast if any.
**Level 3**: A list of all 3rd level spells this class can cast if any.
**Level 4**: A list of all 4th level spells this class can cast if any.
**Level 5**: A list of all 5th level spells this class can cast if any.
**Level 6**: A list of all 6th level spells this class can cast if any.
**Level 7**: A list of all 7th level spells this class can cast if any.
**Level 8**: A list of all 8th level spells this class can cast if any.
**Level 9**: A list of all 9th level spells this class can cast if any.

### Class Data

Class Data contains all information the app needs to roll on a random table using the [random command](#random). Some of the tables here are also used in [random loot generation](#random-loot-generation) such as enchantments and spell scrolls. Any text enclosed in [] will be read as a class that should be randomly rolled then replaced in line. For example, if we wanted to generate a random npc using their gender, race, and alignment, we could set up a table with a single field "[gender] [race] [alignment]" and, assuming these 3 random tables are defined, executing the `random npc` command would generate an npc with a random gender, race, and alignment all at once. These are the fields required to be defined:
- **Class**: The name of the table to be referenced when executing the [random command](#random).
- **Instances**: This can cover an unlimited number of rows. Each field is an item that can be rolled when randomized. Adding duplicates of the same item will allow the randomization to be weighted.

### Armor Data

Armor Data contains all information the app needs about every armor. This data is used in [random loot generation](#random-loot-generation) whenever an armor is generated as well as for displaying information about a given armor using the [info command](#info). These are the fields required to be defined:
- **Name**: The name of the armor.
- **Base AC**: The amount of AC the armor gives before adding bonus from dexterity, 10 if none.
- **AC Mod**: A description of how dexterity bonus modifies the AC of the armor such as "+Dex" for light armors and "+Dex(max 2)" for medium armors.
- **Class**: A type of armor it is categorized as such as robe, light, medium, or heavy. This is also used to select the correct type of random enchantment if this armor is generated with one.
- **Value**: The cost in gold of the armor.
- **Str Req**: The strength requirement of the armor to prevent a 10 movement speed penalty.
- **Stealth**: "Disadvantage" should be in this field if this armor imposes disadvantage on stealth checks.
- **Min Level**: The minimum average level the party must be for this armor to appear as random loot or in shops.
- **Max Level**: The maximum average level the party can be before this armor no longer appears as random loot or in shops.

### Weapon Data

### Loot Data


## Generating a Random Encounter

Random encounters can be generated in two ways: using the [encounter command](#encounter) or the [auto command](#auto). The encounters generated will always scale with the average level of the party, following the encounter building rules in the Dungeon Master's Guide, and you will be given the choice of its difficulty between Easy, Medium, Hard, Deadly, or Random.

The [encounter command](#encounter) is useful for generating encounters based on environment. The environment of each creature can be found in the 'Environments' field of the creature data file. Some common environments include arctic, coast, desert, forest, plains, hills, mountain, swamp, cave, ocean, city, and a number of planes. For example, if we want to generate a random encounter of medium difficulty in the arctic environment excluding creatures from other planes for our party with an average level of 12, we would enter the command `e arctic`, choose the third option "Medium" for the difficulty, and say "no" to the prompt asking if extraplanar creatures should be included. The app will then present this list of options for encounters:
- 1 adultwhitedragon (CR 13)
- 3-4 fleshgolem (CR 5)
- 2 frostgiant (CR 8)
- 5-6 helmedhorror (CR 4)
- 3 mammoth (CR 6)
- 7-8 manticore (CR 3)
- 5-6 orcwarchief (CR 4)
- 3-4 revenant (CR 5)
- 3-4 troll (CR 5)
- 7-8 veteran (CR 3)
- 3-4 werebear (CR 5)
- 7-8 winterwolf (CR 3)
- 7-8 yeti (CR 3)
- 3-4 youngremorhaz (CR 5)
- 3 youngwhitedragon (CR 6)
- 2 shoosuva (CR 8)
- 5-6 warlockofthearchfey (CR 4)
- 3 warlockofthegreatoldone (CR 6)

The [auto command](#auto) is useful when you already know which creatures you want in an encounter, but don't know how many of each to include. For example, if we wanted to generate a hard difficulty encounter for our 12th level party using yetis, winter wolves, and frost giants, we would enter the command `auto frostgiant,winterwolf,yeti` and choose Hard as the difficulty and be presented a list of every possible valid combination of these creatures for our party, which looks like this:

Option 1: Random\
Option 2: frostgiant:1|winterwolf:1|yeti:5 (Hard)\
Option 3: frostgiant:1|winterwolf:2|yeti:4 (Hard)\
Option 4: frostgiant:1|winterwolf:3|yeti:3 (Hard)\
Option 5: frostgiant:1|winterwolf:4|yeti:2 (Hard)\
Option 6: frostgiant:1|winterwolf:5|yeti:1 (Hard)\
Option 7: frostgiant:1|winterwolf:1|yeti:6 (Hard)\
Option 8: frostgiant:1|winterwolf:2|yeti:5 (Hard)\
Option 9: frostgiant:1|winterwolf:3|yeti:4 (Hard)\
Option 10: frostgiant:1|winterwolf:4|yeti:3 (Hard)\
Option 11: frostgiant:1|winterwolf:5|yeti:2 (Hard)\
Option 12: frostgiant:1|winterwolf:6|yeti:1 (Hard)\
Option 13: frostgiant:2|winterwolf:1|yeti:1 (Hard)\
Option 14: frostgiant:2|winterwolf:1|yeti:2 (Hard)\
Option 15: frostgiant:2|winterwolf:2|yeti:1 (Hard)\
Option 16: frostgiant:2|winterwolf:1|yeti:3 (Hard)\
Option 17: frostgiant:2|winterwolf:2|yeti:2 (Hard)\
Option 18: frostgiant:2|winterwolf:3|yeti:1 (Hard)

Choosing any of theese options will create the encounter with the appropriate number of creatures. So choosing option 11 would create an encounter consisting of 1 frost giant, 5 winter wolves, and 2 yetis. There is also an "All" difficulty option which will display every possible combination across all four difficulty levels.

## Random Loot Generation

## Using the App as a Player

### Roll Modifiers

When the app is in player mode, every command that makes a roll allows extra optional arguments that can modify the roll. These are the arguments and how they alter the roll being made:
**a**: Advantage - gives advantage on the roll, rolling two dice and taking the higher result
**d**: Disadvantage - gives disadvantage on the roll, rolling two dice and taking the lower result
**g**: Guidance - adds a d4 to the roll
**b**: Bane - subtracts a d4 from the roll
**h**: Hex - adds a d6 of necrotic damage to every hit
**hm**: Hunter's Mark - add a d6 of additional damage to every hit
**hc**: Hexblade's Curse - adds proficiency bonus to damage rolls and triggers a critical hit on attack rolls of 19s
**bs**: Bladesong - adds intelligence bonus to concentration checks
**[x]d[y]**: Custom Modifier - adds a bonus to the roll equal to xdy (the dice calculation given)

Example 1: If we want to make a charisma check with advantage, we would enter the command `cha a`
Example 2: If we want to make a set a melee attacks against a target we have marked with hunter's mark while we are under the effect of a bless spell (adding 1d4 to attack rolls), we would enter the command `m g a`. Note that the 'g' and 'a' modifiers can be entered in any order. 
Example 3: If we want to cast the firebolt spell with disadvantage and we have a feature that lets us deal an extra 2d4 damage with this spell. We would enter the command `u firebolt d 2d4`. Note that the 'd' and '2d4' modifiers can be entered in any order.

## Opening a Bookmark

Using the [open command](#open), it is possible to search for any bookmark that has been defined in [Bookmark Data.csv](#bookmark-data) which will open the bookmark's source PDF to the page specified. This command requires Adobe Acrobat Reader to be installed on your machine, as well as your own digital copies of the PDFs. There are currently over 2000 bookmarks covering every class, subclass, spell, feat, creature, item, race, and other important sections across 16 different PDFs. For example, typing the command `open skeleton` will open the monster manual to the page where the skeleton's stat block resides. Additionally, each bookmark contains data that includes its type, sourcebook, or any other relavant categorizations relating to its type such as spell school for spells, item rarity for items, or source class for subclasses. For instance, the command `open ,item,veryrare` will present a list of every very rare item and give the option to open the PDF page of any of them.

## Rolling on Custom Random Tables

The [random command](#random) will return a random item from the given list in [Class Data.csv](#class-data). There are currently 120 random tables ranging from NPCs traits, urban encounters, taverns, and traps to various loot items such as enchantments, potions, gems, ans valuable art pieces. For example, `random feat` will return a random feat and `random spell5` will return a random 5th level spell. The loot system and a number of other commands that generate various random things make heavy use of the lists in this file. 

## Casino Overview

Using the [casino command](#casino) will open the casino section of the app. Hitting the enter key or entering the commands 'done' or 'leave' will return to the main section of the app. Entering the name of a game will play the game. Dragon's Hoard, Hand of Fate, and Faerûn Keep 'Em can be abbreviated as 'dh', 'hof', and 'fke' respectively.

This app currently has 8 casino-style games that can be run to entertain the players should they have the desire to do some gambling:
- [Roulette](#roulette)
- [High-Low](#high-low)
- [Slots](#slots)
- [21](#21) (dice-based blackjack)
- [Gyp](#gyp) (a variation of craps)
- [Dragon's Hoard](#dragons-hoard)
- [Hand of Fate](#hand-of-fate)
- [Faerûn Keep 'Em](#faerûn-keep-em) (dice-based texas hold 'em)

Detailed descriptions of the games can be found below in [Casino Games Details](#casino-games-details), or by using the 'help' command along with the name of the game. The three table games that have rounds of betting and secret rolls to simulate cards (Dragon's Hoard, Hand of Fate, and Faerun Keep 'Em), have a similar set of features such as random NPC generation to fill the table, the ability to gain or conceal information with Insight and Deception checks respectively, and a [set of commands](#casino-commands) for raising, folding, calling, checking the pot, adding or removing NPCs to the table, and seeing who is at the table. The DM controls the NPC's betting decisions. The app automatically tracks whose turn it is to bet, how much is required to be bet to continue playing the hand, what players are still active in the hand, the money in the pot, and which player has the winning hand.

### Casino Games Details

#### Roulette
Follows the rules and payouts of a traditional double-zero roulette game.\
Any number of bets may be made before the roulette is spun, and their amounts must be declared in advance.\
The valid bet types are a single number, 'high', 'low', 'red', 'black', 'green', 'even', 'odd', or 'dozen1'/'dozen2'/'dozen3'.\
Payouts: single number - 35:1, green - 17:1, dozen1/2/3 - 2:1, and high/low/red/black/even/odd - 1:1

#### High-Low
A simple game in which the player places a bet in advance. The dealer rolls a d20, and the player must guess whether the next roll will be higher or lower than the first roll.\
The player wins if the guess is correct and loses if the rolls are the same.\
The payout for winning is 1:3

#### Slots
Simulates slots using dice. The player must pay 7 gold to play.\
3d6 is rolled to simulate the slots, and payouts are given based on the result.\
If no dice match, the player wins gold equal to the highest number rolled.\
If two dice match, the player wins gold equal to the total of the matching dice.\
If all three dice match, the player wins gold equal to double the total of the dice.\
If 666 is rolled, the player wins 100 gold!

#### 21
A dice simulation of blackjack.\
Each player places a bet before cards are dealt. The dealer rolls 2d12 and reveals one result.\
The players then roll 2d12 and may roll any number of additional d12s. Going over 21 is a bust and is a loss for the player.\
11s and 12s count as 10s, and 1s may count as 1 or 11.\
Getting a 21 on the opening hand results in a 1.5:1 payout unless the dealer also gets 21.\
The player wins if they do not bust and have a hand higher than the dealer's or the dealer busts.\
The payout for winning is 1:1\
If it is a tie, the bet is not lost

#### Gyp
A simple dice-rolling game.\
The player places a bet and then rolls 2d6. If the result is 7 or 12, the player wins.\
Otherwise, the player loses unless they double their bet to roll another d6 and try to reach 7 or 12.\
The payout for winning is 2:1

#### Dragon's Hoard
Dragon's Hoard is a dice-rolling table game with 3 rounds of betting.\
Each player rolls 4d6 in secret followed by a round of betting.\
After each round of betting, except the final round, a d6 is rolled and any dice rolled that match this number do not count toward the total.\
Then all dice are revealed. The player that has not folded with the highest total wins.\
Along the way, players can use deception to bluff, insight to read other players, and sleight of hand to try to cheat.\
Note: the casino takes 10% of every pot

#### Hand of Fate
Hand of Fate is a dice-rolling table game with 3 rounds of betting.\
Initially, each player rolls a d8 in secret followed by a d6, then a d4 after each round of betting.\
After each roll, there is a round of betting. The player with the highest total wins.\
Along the way, players can use deception to bluff, insight to read other players, and sleight of hand to try to cheat.\
Note: the casino takes 10% of every pot

#### Faerûn Keep 'Em
Faerûn Keep 'Em is a dice-based simulation of Texas Hold 'Em.\
The dice rolled are d12s.\
Flop = Flip, Turn = Twist, River = Stream\
Best to worst hands are as follows (note that a straight beats a full house as it is harder to achieve with dice):
- Royal Straight (12-11-10-9-8)
- Five-of-a-Kind (all 5 dice are the same number)
- Four-of-a-Kind (4 of the dice are the same number)
- Straight (all 5 dice are consecutive values, 3-4-5-6-7, for example)
- Full House (a three-of-a-kind of one number plus a pair of another)
- Three-of-a-Kind (3 of the dice are the same number)
- Two Pairs (2 pairs of different numbers)
- One Pair (2 of the dice are the same number)
- No Hand (all dice are different numbers and do not form a straight)

## Documentation

Below is documentation for every available command in the app along with a description and example of how to use it. Each of these descriptions is also available within the app using the [help command](#help) followed by the name of the command. Most commands have a shorthand to make typing them faster which, is denoted by a '/' in the usage line. For example, the "dropconcentration" command can also be executed by typing simply `dc`. Any word in the usage description enclosed in square brackets is a variable and any text enclosed in parenthesis is optional.

### Universal Commands

These commands can be used both inside and outside of combat.

#### help
Gives a short description of a command followed by usage information or lists all commands\
Usage: h/help ([command])\
Note: variables are enclosed in square breackets i.e. [command] and optional arguments are given in parenthesis i.e. ([command])

#### spell
Displays information on the given spell, pulled from the ability data and spell list data tables\
Usage: spell [spell name]

#### spelllist
Displays the list of spells that a given class can learn\
Usage: sl/spl/spelllist \[class](,[subclass]) ([spell level])\
Example 1: `sl druid` would print all spells available to druids\
Example 2: `sl rogue,arcanetrickster 1` would print all first level spells available to an arcane trickster rogue

#### open
Opens to the correct pdf page of the string given, including things such as creatures, classes, races, and spells, using additional optional arguments to narrow the search\
Usage: o/open \[string](,[searchArg1],[searchArgs2],...)\
Example: We want to reference the spell resurrection. We would type `open resurrection` and the player's handbook would open to the page containing the resurrection spell.\
Example 2: We want to reference the druid class, but not the creature named druid. We could either type `open druid,class` to specify we specifically want the druid class OR `open druid,phb` to specify that we want the druid from the player's handbook\
Note: This command requires some pdf reader, such as Acrobat Reader DC, to be installed\
Note 2: Additional bookmarks can be set using the 'Bookmark Data' file\
Note 3: If used during an encounter on a creature's turn, simply entering 'open' will try to open the bookmark for the current creature

#### roll
Simulates rolling dice and prints the total result\
Usage: roll ([number of rolls]d\[type of die](+[number of rolls]d[type of die]...))\
Note: the roll command will also accept whole integers as input\
Note 2: if no dice are given, it will roll 1d20\
Example: `roll 2d4+3` will roll a d4 twice, then add 3 and print the total

### Combat-Only Commands

These commands can only be used inside of a combat encounter.

#### jump
Jumps to the given actor's turn temporarily, then returns to the previous actor when the turn is over\
Usage: j/jump [actor]\
Note: If you want this jump to consume the actor's reaction, use react instead

#### react
Jumps to the given actor's turn temporarily, using that actor's reaction, then returns to the previous actor when the turn is over\
Usage: react [actor]\
Note: If you don't want this jump to consume the actor's reaction, use jump instead

#### same
Repeats the last stored action of the actor, asking for a reroll if needed (player weapon attacks only)\
Usage: s/same ([new roll])

#### skip
Skips the current player's turn\
Usage: skip\
Note: Empty input will also result in skip

#### display
Displays different information based on the argument given\
display hp - prints hp values of all creatures in the encounter\
display order - prints the initiative order, starting at the top\
display trigger - prints the stats of all active trigger abiities\
display stats - prints all stats of either the current actor or the given target argument\
display [stat] - prints the specific stat given of either the current actor or the given target\
Usage: d/display hp/order/trigger/stats/[stat] ([target])\
Note: This command can also be used [outside of an encounter](#display-1) to check player stats

#### move
Displays the movespeed of the current actor or given actor\
Usage: move ([target])

#### back
Returns to the previous actor's turn and restores all statuses\
Usage: b/back

#### melee
Executes a standard melee attack on the specified target\
Player Usage: m([attack index])/melee [target] [roll]\
Enemy Usage: m([attack index])/melee [target] (+/-[bonus])\
Note: The attack index is used to indicate which melee attack action should be performed if multiple are given (0 is the default index)

#### ranged
Executes a standard ranged attack on the specified target\
Player Usage: r([attack index])/ranged [target] [roll]\
Enemy Usage: r([attack index])/ranged [target] (+/-[bonus])\
Note: The attack index is used to indicate which ranged attack action should be performed if multiple are given (0 is the default index)

#### fob
Executes the monk's Flurry of Blows ability by adding an extra off-hand attack\
Player Usage: fb([attack index])/fob [target] [roll]\
Enemy Usage: fb([attack index])/fob [target]\
Note: The attack index is used to indicate which melee attack action should be performed if multiple are given (0 is the default index)

#### use
Uses the specified ability given in the creature or player data table on the specified targets\
Usage: u/use [ability] ([target],[target2]...)\
Note: targets are only optional for abilities that create a trigger\
Note 2: self, allies, enemies, and all are all valid targets\
Note 3: This command can also be used [outside of an encounter](#use-1) to set up buffs before combat begins

#### scroll
Uses the given ability from abilityData on the specified targets, assigning the Spell DC as appropriate for a spell scroll of that level\
Usage: scroll [ability] \[target](,[target2]...) ([dc bonus])\
Note: self, allies, enemies, and all are all valid targets

#### trigger
Triggers a stored ability designated as a trigger ability on the current actor or a target actor\
Usage: t/trigger [name] ([target])\
Note: in order for trigger to work, the trigger ability must have already been used by another character\
Example: druid2 has the use ability moonbeam. moonbeam is a trigger spell that we would activate whenever a creature enters the spell's area for the first time on a turn or starts its turn there, as per the description of the spell.\
First, we type `u moonbeam` (giving no target since it does not activate when cast) on druid2's turn to cast the spell, then, when any creature triggers the spell by walking into it on their turn or starting their turn in its area, we type `t moonbeam` to activate the spell on them, which forces them to make a con save or take 2d10 radiant damage, half on a success.\
Note 2: If we wanted to cast a trigger spell that can trigger immediately, such as spiritualwepaon, a target would be given on the initial cast.\
Note 3: 'self', 'allies', 'enemies', and 'all' are valid target names.

#### flank
Executes a melee attack from a flanking position, giving advantage on all attacks assuming the creature is not immune to being flanked\
Player Usage: flank([attack index]) [target] [roll]\
Enemy Usage: flank([attack index]) [target]\
Note: The attack index is used to indicate which melee attack action should be performed if multiple are given (0 is the default index)

#### recklessattack
Executes a reckless attack on target, giving advantage on all attacks for and against the actor for a turn\
Player Usage: ra([attack index])/recklessattack [target] [roll]\
Enemy Usage: ra([attack index])/recklessattack [target]\
Note: The attack index is used to indicate which melee attack action should be performed if multiple are given (0 is the default index)

#### am
Executes a melee attack with advantage\
Player Usage: am([attack index]) [target] [roll]\
Enemy Usage: am([attack index]) [target]\
Note: The attack index is used to indicate which melee attack action should be performed if multiple are given (0 is the default index)

#### ar
Executes a ranged attack with advantage\
Player Usage: ar([attack index]) [target] [roll]\
Enemy Usage: ar([attack index]) [target]\
Note: The attack index is used to indicate which ranged attack action should be performed if multiple are given (0 is the default index)

#### dm
Executes a melee attack with disadvantage\
Player Usage: dm([attack index]) [target] [roll]\
Enemy Usage: dm([attack index]) [target]\
Note: The attack index is used to indicate which melee attack action should be performed if multiple are given (0 is the default index)

#### dr
Executes a ranged attack with disadvantage\
Player Usage: dr([attack index]) [target] [roll]\
Enemy Usage: dr([attack index]) [target]\
Note: The attack index is used to indicate which ranged attack action should be performed if multiple are given (0 is the default index)

#### sneakattack
Executes a sneak attack on the target\
Player Usage: sa([attack index])/sneakattack [target] [roll]\
Enemy Usage: sa([attack index])/sneakattack [target]\
Note: The attack index is used to indicate which melee attack action should be performed if multiple are given (0 is the default index)\
Note 2: Only the first attack that hits will trigger the sneak attack damage as expected\
Note 3: in order to sneak attack with a ranged attack, use sar or sneakattackr instead

#### greatweaponmaster
Performs a great weapon master attack, giving the attacker -5 to hit and +10 to damage\
Player Usage: gwm([attack index])/greatweaponmaster [target] [roll]\
Enemy Usage: gwm([attack index])/greatweaponmaster [target]\
Note: The attack index is used to indicate which melee attack action should be performed if multiple are given (0 is the default index)

#### sharpshooter
Performs a sharpshooter attack, giving the attacker -5 to hit and +10 to damage\
Player Usage: ssr([attack index])/sharpshooter [target] [roll]\
Enemy Usage: ssr([attack index])/sharpshooter [target]\
Note: The attack index is used to indicate which ranged attack action should be performed if multiple are given (0 is the default index)

#### aoo
Allows another character to perform a melee attack on the current actor, used for attacks of opportunity\
Player Usage: aoo [attacker] [roll]\
Enemy Usage: aoo [attacker]

#### attack
Excutes an attack from one character to another out of turn order, might be used to check values or in rare cases of AoOs\
Player Usage: attack [player] [target] [roll]\
Enemy Usage: attack [enemy] [target]

#### damage
Deals damage to a creature or creatures out of turn order, used for hp adjustments and misc cases where damage should be dealt\
Usage: dmg/damage \[creature](,[creature2]...) [amount] ([type],[type2]...)\
Note: the types of the damage dealt can be specified at the end to apply immunities, vulnerabilities, and resistances

#### grapple
Used for making a grapple check with the target\
Usage: g/grapple [target]\
Note: this command can be used to start a grapple, make grapple checks, or escape a grapple

#### escape
Used to escape a grapple\
Usage: esc/escape\
Note: if the current actor is grappled by more than one enemy, you will be asked to choose which grapple to escape

#### aid
Executes the help combat maneuver, giving the target ally advantage on his/her next attack against a target enemy in their melee range\
Usage: aid [ally] [enemy]\
Note: the app actually gives advantage on the next attack regardless of the target. Try to remind the player to attack the target he/she has advantage on

#### dodge
Executes the dodge combat maneuver, giving the user advantage on dexterity saving throws and enemies disadvantage on their attacks made against the user for a turn\
Usage: dodge

#### shove
Executes the shove combat maneuver, allowing the actor to prone an enemy or push them back\
Usage: shove [target]

#### rage
Executes the barbarian's rage ability by giving them a damage bonus to their melee weapon attacks and resistance to bludgeoning, piercing, and slashing damage\
Usage: rage

#### dispel
Displays all active effects on a target and gives the option to remove any of them\
Usage: dispel \[target](,[target2]...)

#### turn
Used to Turn Undead on the given targets\
Usage: turn \[target](,[target2]...)

#### adv
Gives the target advantage on the specified check\
Usage: adv [target] [check type] ([duration])\
Example: `adv player1 con 3` would give player1 advantage on constitution checks for 3 turns

#### dis
Gives the target disadvantage on the specified check\
Usage: dis [target] [check type] ([duration])\
Example: `dis orc2 chasaves 5` would give orc2 disadvantage on charisma saving throws for 5 turns

#### dropconcentration
Dispels all effects that the given actor is currently concentrating on\
Usage: dc/dropconcentration ([target])\
Note: if no target is given, it will default to the current actor

#### buff
Gives a buff that lasts a specified number of rounds or until the end of the encounter\
Usage: buff [target] [stat] [amount] ([duration])\
Note: debuffs can be given by inputting a negative value for amount\
Note: the duration variable should be given in number of turns\
Note: the valid stat arguments are currently ac, str, dex, atk, dmg, hp, saves, strsave, dexsave, consave, intsave, wissave, chasave, and size

#### dot
Applies a DoT to the target\
Player Usage: dot [target] [damage] actor/target ([save type] [save DC] negates/half) ([damageType1],[damageType2]...) ([duration])\
Note: a calculation can be provided for the damage or duration\
Note 2: the fourth parameter indicates whether the DoT deals damage at the start of the DoT owner's turn (actor) or the DoT target's turn (target)

#### cc
Places a status effect on the target for a number of turns, and reminds the DM on that player's turn\
Usage: cc [target] [effect] ([duration])\
Note: if no duration is given, the effect will last until it is manually cleared\
Note 2: actorstart/actorend/targetstart/targetend are all valid durations meaning that at the start or end of the actor or target's next turn, the cc will expire

#### prone
Prones the given actor\
Usage: prone ([target])\
Note: the action can be undone using the stand command

#### stand
Makes the given actor stand up, removing the prone effect\
Usage: stand ([target])\
Note: this command has no effect on an actor that is not prone

#### heal
Heals a creature out of turn order, used for spells, potions, and misc cases\
Usage: heal \[creature](,[creature2]...) [amount]\
Note: on an enemy's turn, heal will accept an equation such as 1d8+3 as the amount argument

#### kill
Instantly kills a creature or player, removing it from the encounter\
Usage: kill \[target](,[target2]...)

#### add
Adds allies or enemies to the encounter\
Usage: add/adda/adde [creature] [number]\
Note: use 'adda' to add allies and 'adde' to add enemies

#### mindcontrol
Simulates a mindcontrol, turning a player into a creature or a creature into a player\
Usage: mc/mindcontrol [target] ([duration])

#### shapeshift
Simulates a shapeshift by replacing the creature's current data  with that of another creature type\
Usage: ss/shapeshift [creature] ([duration])

#### abilities
Prints the "Abilities Info" cell of the given creature from the creature data table or print all use abilities of a player\
Usage: a/abilities ([target])\
Note: if no target is given, it will attempt to display the abilities of the current actor

#### sethp
Sets a creature's hp to the given value\
Usage: sethp [creature] [new hp]

#### addtemphp
Adds a given number of temporary hit points to the given creature\
Usage: addtemphp [creature] [temp hp]\
Note: This will give temporary hit point regradless or whether the creature previously had temporary hp

#### str
Makes a strength save for every target given, but the targets must be all players or all enemies\
Player Usage: str \[target](,[target2]...) \[roll](,[roll2]...)\
Enemy Usage: str \[target](,[target2]...)

#### dex
Makes a dexterity save for every target given, but the targets must be all players or all enemies\
Player Usage: dex \[target](,[target2]...) \[roll](,[roll2]...)\
Enemy Usage: dex \[target](,[target2]...)

#### con
Makes a constitution save for every target given, but the targets must be all players or all enemies\
Player Usage: con \[target](,[target2]...) \[roll](,[roll2]...)\
Enemy Usage: con \[target](,[target2]...)

#### int
Makes an intelligence save for every target given, but the targets must be all players or all enemies\
Player Usage: int \[target](,[target2]...) \[roll](,[roll2]...)\
Enemy Usage: int \[target](,[target2]...)

#### wis
Makes a wisdom save for every target given, but the targets must be all players or all enemies\
Player Usage: wis \[target](,[target2]...) \[roll](,[roll2]...)\
Enemy Usage: wis \[target](,[target2]...)

#### cha
Makes a charisma save for every target given, but the targets must be all players or all enemies\
Player Usage: cha \[target](,[target2]...) \[roll](,[roll2]...)\
Enemy Usage: cha \[target](,[target2]...)

#### addmisc
Adds a miscellaneous stat with the given argument to the given target (or targets)\
Usage: addmisc \[target](,[target2]...) [stat] ([argument])\
Example: `addmisc orc1,orc2,skeleton1 parry 2` would give orc1, orc2, and skeleton1 the parry ability, grating +2 AC when used

#### editmisc
Edits a miscellaneous stat, replacing its argument with the given argument on the given target (or targets)\
Usage: editmisc \[target](,[target2]...) [stat] [argument]\
Example: `editmisc veteran1,veteran2 parry 4` would change captain1 and captain2's parry arguments to 4 (assuming they had the parry ability)

#### delmisc
Deletes a miscellaneous stat from the given target (or targets)\
Usage: delmisc \[target](,[target2]..) [stat]\
Example: `delmisc zombie1,zombie2 uf` would remove zombie1 and zombie2's undead fortitude ability

#### done
Instantly ends the encounter\
Usage: done

### Non-Combat Commands

These commands can only be used outside of a combat encounter.

#### test
Loads the test encounter from the test encounter file\
Usage: test

#### player
Initiates player mode, loading the given characters from the character data table\
Usage: player ([player name1],[player name2],...)\
Note: if no players are given, it will prompt the user to enter character names

#### casino
Initiates casino mode, allowing access the casino games\
Usage: casino

#### load
Loads an encounter or battle royale from the encounter file\
Usage: load encounter/battleroyale\
Note: this command is useful for recovering an encounter that was lost due to ending the session or an unexpected crash

#### create
Creates an encounter, a blacksmith, or magic shop\
Usage: create encounter/blacksmith/magicshop ([size])\
Note: blacksmith and magic shop take an extra argument - size; the valid inputs for size are small, medium, and large

#### battleroyale
Creates a battle royale encounter, which means there are no enemy creatures and the players are expecting to fight amongst themselves\
Usage: br/battleroyale

#### random
Prints a random item from the given class from the class data file\
Usage: random [class]

#### encounter
Generates a list of potential encounters for the given environment using either a random or user-given difficulty\
Usage: e/encounter [environment]\
Note: urban is also a valid environment, with its own special rules for generating an encounter

#### auto
Automatically generates an encounter using the given creatures and a random or given difficulty\
Usage: auto \[creature1](,[creature2]...)\
Note: you will be able to choose out of a list of valid encounters

#### loot
Prints a random loot item based on the given roll and loot data table\
Usage: loot [roll]

#### info
Prints detailed information about an armor or weapon\
Usage: info [weapon/armor]

#### hitbox
Generates a random item with better odds of receiving higher-tier items and items with enchantments\
Usage: hitbox

#### weather
Generates a random weather condition based on the table in the Dungeon Master's Guide\
Usage: weather

#### setlvls
Overrides the average level of the party, number of players in the party, and exp thresholds of the party, affecting the loot drops, items available in shops, and generated encounters\
Usage: setlvls \[level1](,[level2],...)\
Example: `setlvls 2,2,3` would set up a party consisting of two level 2s and one level 3

#### find
Displays all creatures that meet the given parameters\
Usage: find/search [parameter1],[value1] ([parameter2],[value2])...\
Example 1: `find cr,4` would print all creatures with a cr of 4\
Example 2: `find ac,>20` would print all creatures with an ac of at least 20\
Example 3: `find cr,2,3 environment,hills,plains` would print all creatures found in hills or plains that have a cr of 2 or 3\
Example 4: `find environment,forest cr,>3 type,beast,fey` would print all beasts or fey creatures found in the forest that have at least 3 cr

#### addparty
Adds a new party member to the player file from the creature file and updates the app with the new party member's data\
Usage: addparty/addp [creature]

#### format
Launches the format help section to give information about how to format player and creature data\
Usage: format ([field])\
Note: the optional field argument will have the app display information about the specific field given

#### display
Displays one or all of a given player's stats\
display stats - prints all stats of the given player\
display [stat] - prints the specific stat given of the given player\
Usage: d/display stats/[stat] [player]\
Note: This command can also be used [inside of an encounter](#display) to check various encounter information

#### use
Uses the player's specified ability on the specified targets\
Usage: u/use [ability] ([target],[target2]...)\
Note: targets are only optional for abilities that create a trigger\
Note 2: This command can also be used [inside of an encounter](#use)

### Player-Exclusive Commands

These commands can only be used when [using the app as a player](#using-the-app-as-a-player)

#### hd
Rolls the number of hit dice given, or 1 if no number is given, adding the character's con mod to each roll. Useful when spending hit dice during short rests\
Usage: hd ([number])

#### revert
Reverts the character's current shapeshift back to its original form, restoring all stats. Useful when exiting wildshape as a druid or from the polymorph or other similar spells\
Usage: revert

#### conc
Makes a concentration check using the given damage taken number to set the dc, or asks for it if none is given, can be used with [roll modifiers](#roll-modifiers)\
Usage: conc ([damage]) ([rollmod1][rollmod2]...)

#### str
Makes a strength check, can be used with [roll modifiers](#roll-modifiers)\
Usage: str ([rollmod1],[rollmod2]...)

#### ath
Makes an athletics check, can be used with [roll modifiers](#roll-modifiers)\
Usage: ath ([rollmod1],[rollmod2]...)

#### dex
Makes a dexterity check, can be used with [roll modifiers](#roll-modifiers)\
Usage: dex ([rollmod1],[rollmod2]...)

#### init
Makes an initiative check, can be used with [roll modifiers](#roll-modifiers)\
Usage: init ([rollmod1],[rollmod2]...)

#### acr
Makes an acrobatics check, can be used with [roll modifiers](#roll-modifiers)\
Usage: acr ([rollmod1],[rollmod2]...)

#### sle
Makes a sleight of hand check, can be used with [roll modifiers](#roll-modifiers)\
Usage: sle ([rollmod1],[rollmod2]...)

#### ste
Makes a stealth check, can be used with [roll modifiers](#roll-modifiers)\
Usage: ste ([rollmod1],[rollmod2]...)

#### con
Makes a constitution check, can be used with [roll modifiers](#roll-modifiers)\
Usage: con ([rollmod1],[rollmod2]...)

#### int
Makes an intelligence check, can be used with [roll modifiers](#roll-modifiers)\
Usage: int ([rollmod1],[rollmod2]...)

#### arc
Makes an arcana check, can be used with [roll modifiers](#roll-modifiers)\
Usage: arc ([rollmod1],[rollmod2]...)

#### his
Makes a history check, can be used with [roll modifiers](#roll-modifiers)\
Usage: his ([rollmod1],[rollmod2]...)

#### inv
Makes an investigation check, can be used with [roll modifiers](#roll-modifiers)\
Usage: inv ([rollmod1],[rollmod2]...)

#### nat
Makes a nature check, can be used with [roll modifiers](#roll-modifiers)\
Usage: nat ([rollmod1],[rollmod2]...)

#### rel
Makes a religion check, can be used with [roll modifiers](#roll-modifiers)\
Usage: rel ([rollmod1],[rollmod2]...)

#### wis
Makes a wisdom check, can be used with [roll modifiers](#roll-modifiers)\
Usage: wis ([rollmod1],[rollmod2]...)

#### ani
Makes an animal handling check, can be used with [roll modifiers](#roll-modifiers)\
Usage: ani ([rollmod1],[rollmod2]...)

#### ins
Makes an insight check, can be used with [roll modifiers](#roll-modifiers)\
Usage: ins ([rollmod1],[rollmod2]...)

#### med
Makes a medicine check, can be used with [roll modifiers](#roll-modifiers)\
Usage: med ([rollmod1],[rollmod2]...)

#### perc
Makes a perception check, can be used with [roll modifiers](#roll-modifiers)\
Usage: perc ([rollmod1],[rollmod2]...)

#### sur
Makes a survival check, can be used with [roll modifiers](#roll-modifiers)\
Usage: sur ([rollmod1],[rollmod2]...)

#### cha
Makes a charisma check, can be used with [roll modifiers](#roll-modifiers)\
Usage: cha ([rollmod1],[rollmod2]...)

#### dec
Makes a deception check, can be used with [roll modifiers](#roll-modifiers)\
Usage: dec ([rollmod1],[rollmod2]...)

#### inti
Makes an intimidation check, can be used with [roll modifiers](#roll-modifiers)\
Usage: inti ([rollmod1],[rollmod2]...)

#### perf
Makes a performance check, can be used with [roll modifiers](#roll-modifiers)\
Usage: perf ([rollmod1],[rollmod2]...)

#### pers
Makes a persuasion check, can be used with [roll modifiers](#roll-modifiers)\
Usage: pers ([rollmod1],[rollmod2]...)

#### strs
Makes a strength saving throw, can be used with [roll modifiers](#roll-modifiers)\
Usage: strs ([rollmod1],[rollmod2]...)

#### dexs
Makes a dexterity saving throw, can be used with [roll modifiers](#roll-modifiers)\
Usage: dexs ([rollmod1],[rollmod2]...)

#### cons
Makes a constitution saving throw, can be used with [roll modifiers](#roll-modifiers)\
Usage: cons ([rollmod1],[rollmod2]...)

#### wiss
Makes a wisdom saving throw, can be used with [roll modifiers](#roll-modifiers)\
Usage: wiss ([rollmod1],[rollmod2]...)

#### chas
Makes a charisma saving throw, can be used with [roll modifiers](#roll-modifiers)\
Usage: chas ([rollmod1],[rollmod2]...)

#### deaths
Makes a death saving throw, can be used with [roll modifiers](#roll-modifiers)\
Usage: deaths ([rollmod1],[rollmod2]...)

### Casino Commands

#### bet
Places a bet with the given amount. The bet must meet or exceed the highest bet for that round.\
Usage: b/bet [amount]

#### call
Matches the current bet.\
Usage: c/call\
Note: pressing enter without inputting a command will perform a call

#### raise
Calls the current highest bet and raises it by a given amount.\
Usage: r/raise [amount]

#### fold
Forfeits the hand.\
Usage: f/fold

#### insight
Makes an insight check against a particular actor to gain knowledge about their hand.\
Usage: ins/insight [actor]\
Note: the NPC's number may be given in place of their name

#### pot
Checks how much gold is in the pot.\
Usage: pot

#### display
Displays data for the given NPC or the current NPC.\
Usage: d/display ([NPCName])\
Note: the NPC's number may be given in place of their name

#### table
Displays the data for the current table.\
Usage: table

#### leave
Exits the current table game and returns to the main casino menu.\
Usage: leave\
Note: can only be used between hands of table games

#### add
Adds an NPC or player to the table.\
Usage: add p/player/n/npc\
Note: can only be used between hands of table games

#### remove
Removes an actor from the table.\
Usage: remove ([actor])\
Note: if no name is given, you will be presented with a list of options\
Note 2: can only be used between hands of table games

### Misc Data

Misc Data is a field located in [Player Data](#player-data), [Creature Data](#creature-data), and [Character Data](#character-data). It is used to indicate passive abilities and feats. Each misc data stat is seperated by a ; and and each stat can have an argument which is seperated by a -. Below is a list of each valid misc stat, a description of what it does, and what argument it takes if any.

#### bane
A name-based favored enemy effect. The creature type is used as the stat name instead of `bane`.\
Argument: Bonus damage granted when hitting the specified creature type\
Example: `beast-2;orc-1d8` gives 2 extra damage against beasts, and 1d8 extra damage against orcs

#### oh
Sets damage types for on-hit abilities. 'oh' applies to melee and ranged abilities, 'ohm' to melee abilities, and 'ohr' to ranged abilities.\
'ohm0' sets the types for the first set of melee abilities, and 'ohm00' sets the types for the first ability in that set.\
Argument: Each damage type separated by commas\
Example 1: `ohm-poison,paralyze;ohr-sleep` gives melee on-hit abilities poison and paralyze types and ranged on-hit abilities the sleep type.\
Example 2: `ohm0-fire;ohm1-paralysis` gives the first melee attack set fire damage and the second melee attack set paralysis.\
A more specific type always overrides a more general type. For example, `ohm-fire` overrides `oh-poison` for melee abilities.

#### critc
Sets the minimum roll required to score a critical hit. 'mcritc' applies to melee attacks, 'rcritc' to ranged attacks, 'mcritc0' applies to melee attacks in the first set, and 'mcritc00' applies to the first attack in that set.\
Argument: Critical chance\
If no critical chance is given, 20 is assumed. A more specific critical chance overrides a more general one.

#### critd
Sets the damage multiplier for critical hits. 'mcritd' applies to melee attacks, 'rcritd' to ranged attacks, 'mcritd0' applies to melee attacks in the first set, and 'mcritd00' applies to the first attack in that set.\
Argument: Critical damage multiplier\
If no critical damage is given, 2 is assumed. A more specific critical multiplier overrides a more general one.

#### thorns
Deals damage back to an attacker when the character is struck.\
Argument: Damage amount or calculation followed by optional damage types, separated by commas\
Example: `thorns-1d10,piercing,nonmagic` deals 1d10 nonmagical piercing damage back to attackers when this character is hit. The damage argument can be a damage calculation.

#### cleave
Grants the Cleave feat, allowing an extra melee attack after taking down an enemy.\
Argument: None

#### icleave
Grants the Improved Cleave, also called Greater Cleave, feat, allowing an extra melee attack after any killing blow.\
Argument: None

#### regen
Heals the character at the start of its turn and disables regeneration for its next turn after damage of specific types.\
Argument: Healing amount followed by optional disabling damage types, separated by commas\
Example: `regen-10,fire,lightning` heals the character for 10 HP at the start of each turn and disables regeneration for 1 turn after taking fire or lightning damage.\
If at least one disabling type is specified, the creature will not die at 0 HP unless regeneration is disabled.

#### evasion
When the character makes a Dexterity saving throw that allows half damage, it takes no damage on a success and half damage on a failure.\
Argument: None

#### avoidance
When the character makes any saving throw that allows half damage, it takes no damage on a success and half damage on a failure.\
Argument: None

#### iflank
Adds bonus damage to weapon attacks while flanking.\
Argument: Bonus damage

#### mobility
Gives attacks of opportunity against this character disadvantage.\
Argument: None

#### grab
Sets the largest opponent size category the character can attempt to grapple.\
Argument: Maximum number of size categories larger than the character\
Example: `grab-1` allows the character to grapple an opponent up to 1 size category larger.\
If the maximum grapple size is smaller than the character's own size, this stat is not needed.

#### turn
Sets the character's effective level for Turn Undead and Destroy Undead.\
Argument: Turn Undead level\
If no argument is given, the character's level or CR is used.

#### sa
Grants Sneak Attack damage.\
Argument: Sneak Attack damage calculation

#### rage
Sets the damage bonus granted while raging.\
Argument: Rage damage bonus

#### bc
Sets extra damage dice rolled for Brutal Critical on melee weapon critical hits.\
Argument: Brutal Critical damage calculation

#### pr
Grants Persistent Rage, giving rage an unlimited duration.\
Argument: None

#### ham
Grants Heavy Armor Master, subtracting 3 damage from hits with nonmagical weapons.\
Argument: None

#### mdex
Makes melee attacks use Dexterity instead of Strength.\
Argument: None

#### rstr
Makes ranged attacks use Strength instead of Dexterity.\
Argument: None

#### dm
Grants Deflect Missiles.\
Argument: Total damage reduction bonus, usually Dexterity modifier plus monk level

#### oht
Grants the monk Open Hand Technique.\
Argument: None

#### igrapple
Makes a target restrained after the character successfully grapples it.\
Argument: None

#### uf
Grants Undead Fortitude, allowing the character to make a Constitution save after taking lethal damage to remain at 1 HP.\
Argument: None

#### parry
Allows the character to use a reaction to improve its AC against a single melee attack.\
Argument: AC bonus

#### spmod
Sets the creature's spellcasting modifier for spells that use it directly, such as cure wounds or spiritual weapon. This is only necessary when spells use the modifier directly and the creature's modifier is not already its normal value.\
Argument: Spellcasting modifier\
Multiple spellcasting modifiers can be declared by adding a number to the end of `spmod`, such as `spmod1`.

#### splvl
Sets the creature's spellcasting level for cantrips and level-scaled effects. This is only necessary when the creature's spellcasting level differs from its level or CR.\
Argument: Spellcasting level

#### relentless
Allows the first fatal hit equal to or below the argument to leave the creature alive at 1 HP.\
Argument: Maximum damage that can be received while remaining at 1 HP

#### grablimit
Sets the maximum number of opponents the creature can grapple at once. This affects whether the creature seeks new grapple targets while already grappling an opponent.\
Argument: Maximum grappled opponent count\
If one attack can grapple only one opponent, this stat is not needed.

#### bfrenzy
Grants Blood Frenzy, giving advantage on melee attacks against creatures with less than maximum HP.\
Argument: None

#### db
Triggers a named ability when the creature is killed. Targets for the death ability can be selected when it is used.\
Argument: Ability name from `Use Abilities`\
The named ability must be present in the creature's `Use Abilities`.

#### lresist
Grants Legendary Resistance, meaning the creature can choose to automatically succeed a saving throw.\
Argument: Number of uses

#### idsmite
Grants Improved Divine Smite, dealing an additional 1d8 when Divine Smite is used.\
Argument: None

#### pet
Marks a summoned creature or pet as not counting toward the party's average level or taking a share of the party's experience.\
Argument: None\
This stat is significant only for player creatures.

#### passive
Uses named abilities at the start of combat.\
Argument: Ability names separated by commas\
The abilities must be in `Use Abilities` and can only be cast on the actor itself. Trigger abilities are used without a target.

#### reactive
Restores the creature's reaction each turn of combat.\
Argument: None

#### spellreflect
Allows the creature to use its reaction when a single-target spell attack misses it or when it succeeds on a save against a single-target spell, reflecting the spell at another creature within range.\
Argument: Reflection range in feet

#### lactions
Grants legendary actions.\
Argument: Number of legendary actions per round, usually 3

#### indomitable
Allows the creature to reroll failed saving throws.\
Argument: Number of rerolls

#### ud
Grants Uncanny Dodge, allowing a reaction to halve the damage from an attack.\
Argument: None

#### survivor
Heals the creature at the start of its turn while it is above 1 HP and below half maximum HP.\
Argument: Healing amount each turn

#### deathsave
Sets a bonus to death saving throws.\
Argument: Death save bonus

#### dol
Grants Disciple of Life. When the creature casts a healing spell of at least 1st level, each target heals for an additional 2 plus the spell's level.\
Argument: None

#### bh
Grants Blessed Healer. When the creature casts a healing spell of at least 1st level that heals another creature, the caster heals for 2 plus the spell's level.\
Argument: None

#### sm
Grants Shield Master, providing a bonus to Dexterity saves against effects that target only the creature, allowing a reaction to take no damage on a successful Dexterity save that normally deals half damage, and allowing a shove after an attack action.\
Argument: Shield AC bonus

#### gwm
Grants Great Weapon Master, giving an extra attack once per turn after a critical hit or killing blow with a melee weapon.\
Argument: None

#### aop
Grants Aura of Protection, adding a saving throw bonus for allies within 10 feet while the creature is conscious.\
Argument: Saving throw bonus\
The bonus is only applied when it changes a failed save into a successful save.

#### ad
Grants Arcane Deflection, allowing a +2 AC bonus when hit by an attack or a +4 saving throw bonus when failing a save as a reaction.\
Argument: None

#### dfn
Grants necrotic Divine Fury. While raging, the first weapon attack hit each round deals 1d6 necrotic damage plus half the Barbarian level.\
Argument: Barbarian level\
If no argument is given, the creature's level or CR is used.

#### dfr
Grants radiant Divine Fury. While raging, the first weapon attack hit each round deals 1d6 radiant damage plus half the Barbarian level.\
Argument: Barbarian level\
If no argument is given, the creature's level or CR is used.

#### lair
Links the creature to a lair, allowing it to be fought within its own special lair with lair actions and possibly a higher encounter CR.\
Argument: Lair name from Lair Data, usually the creature's name\
If no argument is given, the creature's name is used to search for a lair.

#### ll
Grants Lightning Launcher, dealing an extra 1d6 lightning damage on ranged attacks once per turn.\
Argument: None

#### fi
Grants Fungal Infestation, raising a 1 HP zombie as a reaction when a small or large beast or humanoid dies within 10 feet.\
Argument: None

#### conc
Adds a bonus when the character makes concentration checks to maintain a spell, such as with Bladesong.\
Argument: Saving throw bonus

### Ability Actions

The following is a brief description of every type of ability action and what they do:
- **damage**: Deals the amount of damage of a specified type or types
- **idamage**: Deals the amount of damage of a specified type or types and subtracts it from the target's maximum hit points
- **lifesteal**: Deals the amount of damage of a specified type or types and heals the actor for the amount of damage dealt
- **ilifesteal**: Deals the amount of damage of a specified type or types, heals the actor for the amount of damage dealt, and subtracts it from the target's maximum hit points
- **halfsteal**: Deals the amount of damage of a specified type or types and heals the actor for half the amount of damage dealt
- **ihalfsteal**: Deals the amount of damage of a specified type or types, heals the actor for half the amount of damage dealt, and subtracts it from the target's maximum hit points
- **soulharvest**: Deals the amount of damage of a specified type or types and gives the actor temporary hit points equal to amount of damage dealt
- **isoulharvest**: Deals the amount of damage of a specified type or types, gives the actor temporary hit points equal to amount of damage dealt, and subtracts it from the target's maximum hit points
- **heal**: Heals the target for the amount
- **temphp**: Grants the target an amount of temporary hit points
- **kill**: Instantly kills the target
- **cc**: Attaches a text label to the target that displays at the start of each of its turns, if this is a recognized status condition, the app will automatically enforce any rules associated with it. The recognized status conditions are blind, paralysis, petrification, restrain, prestrain, grapple, stun, sleep, unconscious, invisibility, greaterinvisibility, fear, poison, and incapacitate
- **ccsave**: Same as cc except the target can make a saving throw to remove the effect at the specified time
- **ccsave3**: Same as ccsave except the target must make the saving throw three times before the effect is removed, failing three times instead makes the effect permanent
- **buff**: Buff the specificied stat by an amount
- **debuff**: Debuffs the specified stat by an amount
- **drain**: Removes an amount of a specified stat from the target and grants it to the actor
- **move**: Increases move speed, decreases move speed, or grants a new type a movement such as flying
- **immobilize**: Sets speed to 0
- **grapple**: Grapples the target and sets the escape DC
- **attack**: Makes the specified weapon attack on the target
- **summon**: Summons a specified number of the given creature, the creatures can also be chosen at the time of summoning
- **immunity**: Gives immunity from the given types to the target
- **mc**: Mind controls the target, making a player a creature and a creature a player
- **ss**: Shapeshifts the target into the given creature, the creature can also be chosen at the time of the effect
- **dot**: Applies a damage-over-time effect on the target
- **wound**: Applies a special damage-over-time effect that deals type-less damage, can stack with more applications, can be healed with a medicine check using an action, and is removed via any healing
- **resist**: Gives resistance from the given types to the target
- **vulnerability**: Gives vulnerability to the given types to the target
- **adv**: Gives advantage on rolls of the given types to the target
- **dis**: Gives disadvantage on rolls of the given types to the target
- **react**: Makes the target unable to use reactions
- **prone**: Knocks the target prone
- **misc**: Adds or edits a [misc stat](#misc-data) with the given argument to the target
- **bonusattack**: Gives the target another attack
- **use**: Uses the given ability on the same target
- **useon**: Uses the given ability on a new set of targets
- **onhit**: Adds the given ability as on on-hit ability to the target
- **magicweapon**: Applies bonuses and magical weapons for the Magic Weapon spell
- **magicweapons**: Applies the Magic Weapon spell to all weapons
- **msg**: Displays the given message which can also display the name of the actor and target
- **script**: Runs the given script on the target
- **addtarget**: Adds a number of new targets for the current ability