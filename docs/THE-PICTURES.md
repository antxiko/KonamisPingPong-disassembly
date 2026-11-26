# What the cartridge draws

Under each picture is where it comes from and what is on it.

![The title screen, assembled step by step the way the cartridge does it. The logo is written by 0x4B93 one column at a time from the right, and the 'O' in PONG is not a tile: it is two same-coloured sprites in the same place. Checked against the emulator's VRAM.](imagenes/titulo.png)

*The title screen, assembled step by step the way the cartridge does it. The logo is written by 0x4B93 one column at a time from the right, and the "O" in PONG is not a tile: it is two same-coloured sprites in the same place. Checked against the emulator's VRAM.*

![The table. Its right half is not stored in the cartridge: it is drawn by mirroring the left one byte by byte. Zero bytes different from the emulator's VRAM.](imagenes/pista.png)

*The table. Its right half is not stored in the cartridge: it is drawn by mirroring the left one byte by byte. Zero bytes different from the emulator's VRAM.*

![The level menu, drawn on top of the table once it is up. The five values -1, 3, 5, 7 and 9- come from the table at 0x461F, and the cursor is pattern 0x88 placed at the column it names.](imagenes/nivel.png)

*The level menu, drawn on top of the table once it is up. The five values -1, 3, 5, 7 and 9- come from the table at 0x461F, and the cursor is pattern 0x88 placed at the column it names.*

![The pattern sheet of the middle third. On top, the font: 45 tiles from 0x10, which is the code for '0'. Below, the table and its mirror: where one reads KONAMI, the other reads IMANOK.](imagenes/tiles_pista_1.png)

*The pattern sheet of the middle third. On top, the font: 45 tiles from 0x10, which is the code for '0'. Below, the table and its mirror: where one reads KONAMI, the other reads IMANOK.*

![The company logo, which 0x4A2F draws one row higher on each pass. It is not a stored image: it is three runs of CONSECUTIVE patterns -three from 0x40, eleven from 0x43 and twelve from 0x4E- plus twelve zeros that wipe the previous pass. Zero bytes different from the emulator's VRAM.](imagenes/logotipo.png)

*The company logo, which 0x4A2F draws one row higher on each pass. It is not a stored image: it is three runs of CONSECUTIVE patterns -three from 0x40, eleven from 0x43 and twelve from 0x4E- plus twelve zeros that wipe the previous pass. Zero bytes different from the emulator's VRAM.*

![The sprite pattern table as it stands on the title screen: the balls at their five sizes, the net and the bats. The players are not here: their forty frames are decompressed one at a time, as needed.](imagenes/sprites.png)

*The sprite pattern table as it stands on the title screen: the balls at their five sizes, the net and the bats. The players are not here: their forty frames are decompressed one at a time, as needed.*
