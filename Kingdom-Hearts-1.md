# Kingdom Hearts 1

This page contains the known fields of the vanilla versions of KH1's save file.
Kingdom Hearts Final Mix revisions will be included at the bottom because there aren't that much.

## General info

In all versions of the game the save file is `0x16C00` bytes long.<br>
The save file in the PS2 versions is a memory dump or we can call them a partial emulator save state.<br>
For PS2 FM the currently loaded save file starts at `0x3F8380` in the memory.<br>
For vanilla USA it starts at `0x3F1C90`.<br>
For vanilla JP it starts at `0x3F2080`.

Offset is the start file offset. Size is in bytes and if it's a multibyte structure / value type then the 1st number is the number of instances and the 2nd is the size of the structure / type.

## Vanilla KH1 save file structure

| Offset | Size | Name | Description |
| :----: | :--: | :--: | ----------- |
| 0x00 | 0x04 | Header | Possible version code. 4 for vanilla versions, 5 for Final Mix. |
| 0x04 | 0x0A x 0x74 | Characters | Stats, equipment and abilities of party members. One of them is supposed to be Winnie the Pooh but has unknown normally invalid data. |
| 0x048C | 0x01 | Leveling Path | The Warrior, Guardian and Mystic level up path. The ability/stat table used for leveling up. |
| 0x048D | 0x01 | Leveling Curve | Whether you start your journey at Dawn, Midday or Dusk (the Dead of Night). The EXP table used for leveling up. |
| 0x048E | 0x04 x 0x01 | Party | Who are the 4 party members. |
| 0x0492 | 0x07 x 0x01 | Magic Levels | The tier of each of the 7 spells. |
| 0x0499 | 0x0100 x 0x01 | Inventory | The byte with index `i` stores the amount of item with index `i` in the stock. `0x0499` is technically unknown I just put here for easier indexing though it seems to be unused. |
| 0x0599 | 0x30 x 0x01 | Shared Abilities | The 48 shared ability slots though we all know that there are only 4 shared abilities but hey it's awesome. These work the same as for characters. |
| 0x05CC | 0x01FD | Treasures | The flags for opened treasure chests. Only a portion of them I know are used and the treasure chest flags are only on indices divisible by 4 and only 4 bits are used on a byte at most. Weirdly enough, the chest containing the Aero upgrade in Neverland isn't here but every other chest yes. The clams in Atlantica have their own field see WAY below. |
| 0x07D0 | 0x07 x 0x01 | Summons | They contain the IDs of the unlocked Summons in order you obtain them. There are 7 slots because of Bahamut who was scrapped but his name/command can be added to the Summon menu by filling one of the slots with his ID. |
| 0x07D8 | 0x24 x 0x02 | Heartless Kill Counts | How many Heartless you defeated of each kind. There are 2 unused slots in vanilla that got filled in FM but FM still expands this (see the FM section) and creates 4 unused slots. *This is where the 2 versions start branching for the **first** time.* |
| 0x082C | 0x03 x 0x01 | Shortcuts | Stores the magic spell's ID. Japanese builds: Circle, Triangle, Square; International builds: Triangle, Square, Cross |
| 0x0836 | 0x02 | Curative spells cast on friend | Curative spells cast on friend entry in the —Battle Record—. |
| 0x083E | 0x02 | Heartless defeated | Heartless defeated entry in the —Battle Record—. |
| 0x0844 | 0x02 | Attacks deflected | Attacks deflected entry in the —Battle Record—. |
| 0x0846 | 0x02 | Times taken damage | A hidden statistic. |
| 0x0848 | 0x02 | Total item usage | Total item usage entry in the —Battle Record—. |
| 0x084A | 0x02 | Times hit by an enemy | Times hit by an enemy entry in the —Battle Record—. |
| 0x084C | 0x02 | Party member knockouts | Party member knockouts entry in the —Battle Record—. |
| 0x084E | 0x02 | Times defeated (Death Counter) | Times defeated entry in the —Battle Record—. |
| 0x0856 | 0x02 | Times using your weapon | A hidden statistic. |
| | | | *From this point vanilla and Final Mix are aligned once again.* |
| 0x0E3A | 0x01 | All Dalmatians event | Cutscene flag. |
| 0x0E3C | 0x0A x 0x01 | Dalmatian gifts | Flags for the obtained gifts. The Torn Page shares its byte with the other gift you get at the same time. |
| 0x0E47 | 0x01 | Dalmatian gift ready | You have a gift from Pongo and Perdita. |
| 0x0F26 | 0x01 | Current Cup | |
| 0x0F36 | 0x01 | Phil Cup Progress | Which modes are unlocked/beaten. (Normal, Solo, Time Trial) |
| 0x0F37 | 0x01 | Pegasus Cup Progress | Which modes are unlocked/beaten. (Normal, Solo, Time Trial) |
| 0x0F38 | 0x01 | Hercules Cup Progress | Which modes are unlocked/beaten. (Normal, Solo, Time Trial) |
| 0x0F39 | 0x01 | Hades Progress | Which modes are unlocked/beaten. (Normal, Solo, Time Trial) |
| 0x0F4C | 0x18 x 0x04 | Olympus Coliseum Minigames | Mostly minigame record times of Olympus Coliseum but not always. |
| 0x0F69 | 0x01 | Gold Match Progress | 1 if Gold Match is beaten. The cutscenes stop playing. Part of *Olympus Coliseum Minigames*. |
| 0x0F6A | 0x01 | Platinum Match Progress | 1 if Platinum Match is beaten. The cutscenes stop playing. Part of *Olympus Coliseum Minigames*. |
| 0x101B | 0x01 | Tidus Wins | Number of times YOU won against Tidus. |
| 0x101C | 0x01 | Wakka Wins | Number of times YOU won against Wakka. |
| 0x101D | 0x01 | Selphie Wins | Number of times YOU won against Selphie. |
| 0x1036 | 0x02 | Sora Wins | Number of times Sora won against Riku. |
| 0x1038 | 0x02 | Riku Wins | Number of times Riku won against Sora. |
| 0x103A | 0x01 | Tidus Event | Tidus cutscene watched. Resets on Day 2. |
| 0x103B | 0x01 | Wakka Event | Wakka cutscene watched. Resets on Day 2. |
| 0x103C | 0x01 | Selphie Event | Selphie cutscene watched. Doesn't reset on Day 2. Becomes 2 when you watch the Day 2 cutscene. |
| 0x1114 | 0x01 | Weapon Backup | Keychain used before losing the Keyblade in Hollow Bastion. |
| 0x1207 | 0x06 x 0x01 | Slides | Deep Jungle Slides. |
| 0x1212 | 0x01 | Slides Watched | Deep Jungle Slides. |
| 0x1500 | 0x14 x 0x01 | World Progresses |  |
| 0x16D1 | 0x0A | Raft | Name of the raft. Uses KH1's custom encoding. Vanilla USA/EU, English patched PS2 FM and Remix has the same encoding. |
| 0x16E3 | 0x17 | Journal Characters | Bit field for the Characters tab in Jiminy's Journal. I included its FM size here because the last byte is only used by Red Armor and doesn't interfere with anything in vanilla. Only 16 bytes are used in vanilla JP the other 7 bytes store vanilla USA or FM additions. |
| 0x1703 | 0x0D | Dalmatians | Bit field for the 99 lost puppies. Actually you can toggle them 1 by 1 and not in groups of 3. This only affects Jiminy's Journal and what Pongo and Perdita does when you visit them. You can still obtain the puppies from their chests. |
| 0x1728 | 0x46 x 0x04 | Minigames | Stores the minigame record scores and times. |
| 0x1997 | 0x0A | Journal Chronicles | Bit field for the Chronicles tab in Jiminy's Journal. |
| 0x19C0 | 0x02 | Ansem's Report | Bit field for the Ansem's Report tab in Jiminy's Journal. |
| 0x19C4 | 0x01 | Journal Unlock | Bit field for Jiminy's Journal state related flags. Not completely known but index 3 is the unlock flag and the value 0x1F seems to be for a completed Journal. |
| 0x19C8 | 0x05 | Synthesis Flags | Bit field for the created synthesis recipes. The MIX mark. |

## Character structure

There are 10 characters in order Sora, Donald, Goofy, Tarzan, Winnie the Pooh, Aladdin, Ariel, Jack Skellington, Peter Pan and Beast.<br>
This structure holds their stats, equipment and abilities and `0x74` bytes long.<br>
The table contains relative offsets.

| Offset | Size | Name | Description |
| :----- | :--: | :--: | ----------- |
| 0x00 | 0x01 | Level | The character's level. |
| 0x01 | 0x01 | Current HP | In the save file it's actually the max HP with the equipments' effects applied. In memory it's the current HP. |
| 0x02 | 0x01 | Max HP | The base max HP stat without the effects of the character's equipment. |
| 0x03 | 0x01 | Current MP | Same as Current HP |
| 0x04 | 0x01 | Max MP | Same as Max HP |
| 0x05 | 0x01 | Max AP | Max AP stat. |
| 0x06 | 0x01 | Strength | Strength stat. |
| 0x07 | 0x01 | Defense | Defense stat. |
| 0x08 | 0x10 | Resistances | The base resistance stats without the effects of equipment. The value is the percent of damage you get from the associated element. So normal damage means `100` (`0x64`) and 20% resistance means `80` (`0x50`). These never change normally and defined by btltbl.bin. Only Donald and Goofy differ from getting normal damage from everything. |
| 0x08 | 0x01 | Physical Resistance |  |
| 0x0A | 0x01 | Fire Resistance |  |
| 0x0B | 0x01 | Blizzard Resistance |  |
| 0x0C | 0x01 | Thunder Resistance |  |
| 0x0D | 0x01 | Dark Resistance |  |
| 0x18 | 0x01 | Accessory Slots | The number of usable accessory slots. A character can only have 8 slots at most. |
| 0x19 | 0x08 | Accessories | Each byte contains an item ID and there are 8 slots. |
| 0x21 | 0x01 | Item Slots | The number of usable item slots. A character can only have 8 slots at most. |
| 0x22 | 0x08 | Items | Each byte contains an item ID and there are 8 slots. |
| 0x2A | 0x08 | Unknown | Unknown data. |
| 0x32 | 0x01 | Weapon | The currently equipped weapon's item ID. |
| 0x33 | 0x05 | Unknown | Unknown data. |
| 0x38 | 0x02 | Sub MP | The value behind the orange MP bar. `30` (`0x1E`) is equivalent to 1 MP. In the PS2 versions, it is only read on file load but updated in real time. I analyzed its usage in the Remix versions more due to my level 1 run where it's only loaded if you load your file from the title screen. If you die it doesn't matter if you select Continue or Load Game, the value won't be load but keeps the value from the time of death. This applies to the PS2 versions too. |
| 0x3A | 0x02 | Unknown | Unknown data. |
| 0x3C | 0x04 | EXP | The character's EXP. Normally all characters have the same EXP at all times even Pooh. |
| 0x40 | 0x30 | Abilities | 48 ability slots. Each byte contains an ability ID and a slot's ability is equipped if the byte's value is higher than 0 but the highest bit is 0 which means less than 128. So if bit index 7 is 0 then the ability is active else inactive. The ability menu only shows abilities up to the 1st empty slot. Value 0 means an empty slot despite being technically enabled.
| 0x70 | 0x01 | Spells | The unlocked spells for the character. The highest bit is unused because there are only 7 spells in the game. The Magic command in the Command Menu is unlocked if at least 1 spell is unlocked for Sora. |
| 0x71 | 0x03 | Unknown | Unknown data. |
