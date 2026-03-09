# Kingdom Hearts 1

This page contains the known fields of the vanilla versions of KH1's save file.
Kingdom Hearts Final Mix revisions will be included at the bottom because there aren't that much.

## General info

In all versions of the game the save file is `0x16C00` bytes long.<br>
The save file in the PS2 versions is a memory dump or we can call a partial emulator save state.<br>
For PS2 FM the currently loaded save file starts at `0x3F8380` in the memory.<br>
For vanilla USA it starts at `0x3F1C90`.<br>
For vanilla JP it starts at `0x3F2080`.

## Vanilla KH1 save file structure

| Offset | Name | Description |
| :----- | :--: | ----------- |
| `0x00 - 0x04` | Header | Possible version code. 4 for vanilla versions, 5 for Final Mix. |
| `0x04 - 0x048C` | Characters | Stats, equipment and abilities of party members. One of them is supposed to be Winnie the Pooh but has unknown normally invalid data. |

## Character structure

| Offset | Name | Description |
| :----- | :--: | ----------- |
| `0x00` | Level | The character's level. Range 1 - 100 |
