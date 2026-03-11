# Kingdom Hearts 1

This page contains the known fields of the vanilla versions of KH1's save file.
Kingdom Hearts Final Mix revisions will be included at the bottom because there aren't that much.

## General info

In all versions of the game the save file is `0x16C00` bytes long.<br>
The save file in the PS2 versions is a memory dump or we can call them a partial emulator save state.<br>
For PS2 FM the currently loaded save file starts at `0x3F8380` in the memory.<br>
For vanilla USA it starts at `0x3F1C90`.<br>
For vanilla JP it starts at `0x3F2080`.

If the Offset column contains an interval then it must be read as left inclusive, right exclusive just like the Python indexing syntax so the very 1st interval is equivalent to the Python [0:4] indexing so it contains 4 bytes not 5.

## Vanilla KH1 save file structure

| Offset | Name | Description |
| :----- | :--: | ----------- |
| `0x00 - 0x04` | Header | Possible version code. 4 for vanilla versions, 5 for Final Mix. |
| `0x04 - 0x048C` | Characters | Stats, equipment and abilities of party members. One of them is supposed to be Winnie the Pooh but has unknown normally invalid data. |
| `0x048C` | Leveling Path | The Warrior, Guardian and Mystic level up path. The ability/stat table used for leveling up. |
| `0x048D` | Leveling Curve | Whether you start your journey at Dawn, Midday or Dusk (the Dead of Night). The EXP table used for leveling up. |
| `0x048E - 0x0492` | Party | Who are the 4 party members. |
| `0x0492 - 0x0499` | Magic Levels | The tier of each of the 7 spells. |
| `0x0499 - 0x0599` | Inventory | The byte with index `i` stores the amount of item with index `i` in the stock. `0x0499` is technically unknown I just put here for easier indexing though it seems to be unused. |
| `0x0599 - 0x059C` | The 48 shared ability slots though we all know that there are only 4 shared abilities but hey it's awesome. These work the same as for characters. |
| `0x05CC - 0x07C9` | Treasures | The flags for opened treasure chests. Only a portion of them I know are used and the treasure chest flags are only on indices divisible by 4 and only 4 bits are used on a byte at most. Weirdly enough, the chest containing the Aero upgrade in Neverland isn't here but every other chest yes. The clams in Atlantica have their own field see WAY below. |
| `0x07D0 - 0x07D7` | Summons | The contain the IDs of the unlocked Summons in order you obtain them. There are 7 slots because of Bahamut who was scrapped but his name/command can be added to the Summon menu by filling one of the slots with his ID. |
| `0x07D8 - 0x0820` | Heartless Kill Counts | How many Heartless you defeated of each kind. There are 2 unused slots in vanilla that got filled in FM but FM still expands this (see the FM section) and creates 4 unused slots. This is where the 2 versions branch. |

## Character structure

There are 10 characters in order Sora, Donald, Goofy, Tarzan, Winnie the Pooh, Aladdin, Ariel, Jack Skellington, Peter Pan and Beast.<br>
This structure holds their stats, equipment and abilities and `0x74` bytes long.<br>
The table contains relative offsets.

| Offset | Name | Description |
| :----- | :--: | ----------- |
| `0x00` | Level | The character's level. |
| `0x01` | Current HP | In the save file it's actually the max HP with the equipments' effects applied. In memory it's the current HP. |
| `0x02` | Max HP | The base max HP stat without the effects of the character's equipment. |
| `0x03` | Current MP | Same as Current HP |
| `0x04` | Max MP | Same as Max HP |
| `0x05` | Max AP | Max AP stat. |
| `0x06` | Strength | Strength stat. |
| `0x07` | Defense | Defense stat. |
| `0x08 - 0x18` | Resistances | The base resistance stats without the effects of equipment. The value is the percent of damage you get from the associated element. So normal damage means `100` (`0x64`) and 20% resistance means `80` (`0x50`). These never change normally and defined by btltbl.bin. Only Donald and Goofy differ from getting normal damage from everything. |
| `0x08` | Physical Resistance |  |
| `0x0A` | Fire Resistance |  |
| `0x0B` | Blizzard Resistance |  |
| `0x0C` | Thunder Resistance |  |
| `0x0D` | Dark Resistance |  |
| `0x18` | Accessory Slots | The number of usable accessory slots. A character can only have 8 slots at most. |
| `0x19 - 0x21` | Accessories | Each byte contains an item ID and there are 8 slots. |
| `0x21` | Item Slots | The number of usable item slots. A character can only have 8 slots at most. |
| `0x22 - 0x2A` | Items | Each byte contains an item ID and there are 8 slots. |
| `0x2A - 0x32` | Unknown | Unknown data. |
| `0x32` | Weapon | The currently equipped weapon's item ID. |
| `0x33 - 0x38` | Unknown | Unknown data. |
| `0x38 - 0x3A` | Sub MP | The value behind the orange MP bar. `0x1E` (`30` in decimal) is equivalent to 1 MP. In the PS2 versions, it is only read on file load but updated in real time. In the Remix versions it's not loaded but keeps the previous value. |
| `0x3A - 0x3C` | Unknown | Unknown data. |
| `0x3C - 0x40` | EXP | The character's EXP. |
| `0x40 - 0x70` | Abilities | 48 ability slots. Each byte contains an ability ID and a slot's ability is equipped if the byte's value is higher than 0 but the highest bit is 0 which means less than 128. So if bit index 7 is 0 then the ability is active else inactive. The ability menu only shows abilities up to the 1st empty slot. Value 0 means an empty slot despite being technically enabled.
| `0x70` | Spells | The unlocked spells for the character. The highest bit is unused because there are only 7 spells in the game. The Magic command in the Command Menu is unlocked if at least 1 spell is unlocked for Sora. |
| `0x71 - 0x74` | Unknown | Unknown data. |
