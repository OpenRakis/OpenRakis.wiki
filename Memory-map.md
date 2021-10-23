Memory map of the game as loaded in [dosbox](https://www.dosbox.com/) or [spice86](https://github.com/kevinferrare/spice86).

Entry point is at physical address 0x1ED0 (0000:01ED in segmented representation). Could change if you load the exe somewhere else.


| Address                          | Bounds / length            | Description |
|----------------------------------|----------------------------|-|
| 0x01ED0 (0:1ED)                  | ?                          | Main Code entry point |
| 0x11380 (1138:0)                 | ?                          | Start of main code global variables |
| 0x25480 (0:1ED + 0:234B + 0x100) | Offset from 0x100 to 0x189 | Jump table for Video driver. Code here is loaded from a separate file (dunevga.hsq). Each entry is 3 bytes long jump instruction further down to the actual "private" implementations. |
| 0x2550A (2548:18A)               | 0x2550A to 0x25D38?        | VGA driver global variables |
| 0x25D38                          | Goes up to 0x279A7?        | VGA driver code |
| 0x48320 (0:1ED + 0:4635 + 0x100) | Offset from 0x100 to 0x188 | Jump table 1 for audio driver (Likely there can be 2 audio drivers loaded, one for PCM and one for Midi, but spice86 only supports pc speaker for now) |
| 0x4839B                          | Goes up to 0x483AE         | PC speaker driver code accessible from table 1 |
| 0x483B0 (0:1ED + 0:463E + 0x100) | Offset from 0x100 to 0x188 | Jump table 2 for audio driver |
| 0x4842B                          | Goes up to 0x4843E         | PC speaker driver code accessible from table 2 (same as the one of table 1) |
| 0xA0000                          | Length 0xFA00 (320*200px)  | VGA mode 13 video ram |
| 0xAFA00                          | 0x100 (16*16px)            | Copy of what was under the mouse cursor before displaying it |