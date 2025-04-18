# Diablo 1 assets
The assets of Diablo 1 are stored in [MPQ](http://www.zezula.net/en/mpq/main.html) files. They can be extracted by e.g. the [MPQ Editor](http://www.zezula.net/en/mpq/download.html) using a [listfiles.txt](https://github.com/pionere/devilutionX/blob/master/Packaging/resources/listfiles.txt) file.

The list of necessary MPQ files can be found in the [Installation Guide](https://github.com/pionere/devilutionX/blob/master/docs/installing.md#installing).

# Asset Groups

<details><summary><b>Menu UI</b></summary>

* gfxfile:
	* .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md)*:
	background, fonts, buttons, logo, class selector
	* .[pal](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/PAL.md):
        menu.pal for generic screens, credits.pal for the credits screen.
* sfxfile: .[wav](https://en.wikipedia.org/wiki/WAV)
	* menu move/selection sfx
* txtfile: .[txt](https://en.wikipedia.org/wiki/Text_file#Unix_text_files)
	* credit lines

</details>
<details><summary><b>Cutscenes</b></summary>

* gfxfile:
	* .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md)*:
	the static image of the cutscene
	* .[pal](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/PAL.md):
	one palette file for each cutscene.  
 * videos: .[smk](https://en.wikipedia.org/wiki/Smacker_video) videos (intro + quests)

</details>
<details><summary><b>In-Game UI</b></summary>

* gfxfile: .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md)*
	* panels (talk/quest/char/inventory/spellbook/teams/golddrop)
	* cursors** (see Items)
	* menu button
	* fonts
	* belt
	* flask icons** (in vanilla the files don't have frame headers)
	* durability icons
	* action(walk/attack/skill) icons
* sfxfile: .[wav](https://en.wikipedia.org/wiki/WAV)
	* 1 wav file for each dungeon type which contains the music played on levels of the given dungeon type
* txtfile: .[txt](https://en.wikipedia.org/wiki/Text_file#Unix_text_files)
	* help lines (colored red if the line starts with $)

</details>
<details><summary><b>Dungeon</b></summary>

* gfxfile: .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md#422-level-cel-files) (level CEL file for the normal tiles), *s.[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md#421-regular-cel-files) (CEL file for the special tiles in town\* and in dungeon\*\*)  
        One .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md#422-level-cel-files) file per dungeon types which contains the micros of the sub-tile and one optional *s.[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md#421-regular-cel-files) file might be added to each sub-tile.  
        When processing a sub-tile, the content of .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md#422-level-cel-files) is drawn first.  
	Then the items/objects/players/monsters are drawn. The content of *s.[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md#421-regular-cel-files) is drawn at the end.
	* .[pal](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/PAL.md)  
        ~6 palette files per dungeon type. Randomized, used only one at a time. The last half of the palette is the same in each file to display common assets (items, panels, missiles, players, etc..) properly.

* metadata:
	* .[min](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/MIN-TIL.md) sub-tiles (definition of micro-groups)
	* .[til](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/MIN-TIL.md) tiles (definition of sub-tile quads)
	* .[sol](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/SOL.md) sub-tile flags (blocks path, light, missile etc...)
	* .[tmi](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/TMI.md) sub-tile draw-flags (transparent, redraw, foliage...)
	* .[amp](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/AMP.md) optional automap types.

* mapdata: .[dun](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/DUN.md)  
	One .[dun](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/DUN.md) file for each setmap or setmap-piece.		

</details>
<details><summary><b>Objects</b></summary>

* gfxfile: .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md)**  
	One .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md) file per object type containing the image of the object depending on its placement and/or interaction state, or a sequence of images in case of animated objects
* sfxfile: .[wav](https://en.wikipedia.org/wiki/WAV)  
	One .[wav](https://en.wikipedia.org/wiki/WAV) file which is played only for specific object types.  
	e.g. when a shrine is activated or a barrel is destroyed.

</details>
<details><summary><b>Items</b></summary>

* gfxfile: `Objcurs.cel`** + .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md)**  
	`Objcurs.cel` contains the images of the item (in inventory or on cursor) +  
	One .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md) file per cursor type which contains the drop animation of the item and the item image if it is on the floor (last frame of the drop animation)  
	special case: MAGIC_ROCK - the drop animation is used as normal animation
* sfxfile: .[wav](https://en.wikipedia.org/wiki/WAV)  
	Two .[wav](https://en.wikipedia.org/wiki/WAV) files per cursor type
	1. played when the item is dropped (in the middle of the animation)
	2. played when the item is placed in the inventory or used  

</details>
<details><summary><b>Players</b></summary>

* gfxfile: .[cl2](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md)**  
	9 .[cl2](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md) files with _AS_(_ST_)/_AW_(_WL_)/_AT_/_HT_/_LM_/_FM_/_QM_/_DT_/_BL_ suffix

	* per class (Warrior: _W_, Rogue: _R_, Sorceror: _S_, Monk: _M_, Bard: _R_, Barbarian: _W_)
	* per armor type (Light: _L_, Medium: _M_, Heavy: _H_)
	* per weapon type (Unarmed: _N_, Shield: _U_, Sword: _S_, Sword + Shield: _D_, Bow: _B_, Axe: _A_, Mace: _M_, Mace + Shield: _H_, Staff: _T_)

	which are used to display the player when it stands(in town)/walks(in town)/attacks/got hit/cast light/cast fire/cast magic/dies/blocks  
	8 groups of images for the 8 directions  
	e.g. `WHSAW.cl2` (warrior in heavy armor with sword walking in dungeon)
* sfxfile: .[wav](https://en.wikipedia.org/wiki/WAV)  
	more than 40 sfx-sets which are class dependent, 4 casting effects + swing, walk, block sfx which are not class dependent.

</details>
<details><summary><b>Towners</b></summary>

* gfxfile: .[cel](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md)**  
	a sequence of images to animate the towners
* sfxfile: .[wav](https://en.wikipedia.org/wiki/WAV)  
	greeting sfx + quest messages

</details>
<details><summary><b>Monsters</b></summary>

* gfxfile: .[cl2](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md)**  
	6 .[cl2](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md) files with _N_/_W_/_A_/_H_/_D_/_S_ suffix which are used to display the monster when it stands/walks/attacks/got hit/die/perform a special action.  
	8 groups of images for the 8 directions  
	e.g. `MonsterN.cl2` (Monster standing)  
	* .[trn](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/TRN.md) (optional)
	One trn file per monster type to alter the color of the monster
* sfxfile: .[wav](https://en.wikipedia.org/wiki/WAV)  
	4 .[wav](https://en.wikipedia.org/wiki/WAV) files with _A_/_H_/_D_/_S_ suffix which are played when the monster
		attacks/got hit/die/perform a special action.  
	e.g. `MonsterA.wav` (Monster attacking)

</details>
<details><summary><b>Missiles</b></summary>

* gfxfile: .[cl2](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md)*  
	One or more .[cl2](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md) files. In case of one .[cl2](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md) file the animation is either non-directional, or the frame is selected based on the direction and the animation is 'locked'. In case of multiple .[cl2](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md) files the animation file is selected based on the direction.  
	e.g. `Scubmisb.cl2` (flare of a Snow Witch), `Fireba5.cl2` (fireball to west), `FArrow9.cl2` (fire-arrow to north)  
	* .[trn](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/TRN.md) (optional)  
	One trn file per missile type to alter the color of the missile.
* sfxfile: .[wav](https://en.wikipedia.org/wiki/WAV)  
	0 or more .[wav](https://en.wikipedia.org/wiki/WAV) files which are played when the missile is launched.  
	0 or more .[wav](https://en.wikipedia.org/wiki/WAV) files which are played on impact of the missile.  

</details>


\* CEL file without [frame header](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md#41-cel-frame-header), CL2 without [groups](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md#31-cl2-group-header)

** CEL file with [frame header](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CEL.md#41-cel-frame-header), CL2 with [groups](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md#31-cl2-group-header)

## Remarks
* In case of the cl2 files only the first entry from each [frame](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/CL2.md#4-cl2-frame) is used.

## Palettes
### Half-unique palettes
* main menu
* dungeon levels

#### _Color groups_
Normally the upper 128 bytes (and the first byte) of the palette is shared throughout of the game. These colors are used to draw generic assets like UI, cursor, players, monsters, items, missiles. The first byte is always black, while the upper 128 bytes are shades of blue(8), red(8), yellow(8), orange(8), beige(16), light-blue(16), light-yellow(16), light-orange(16), light-red(16) and gray(16).

#### _Light_
The game engine uses a light-system which handles the colors in groups. Each group of the non-shared colors consists of 16 colors. In order to get the best result, the lightness of the colors in these groups should be linear.

#### _Reserved colors_
The lower 127 bytes are context specific colors. These are used to draw the dungeon, the pages of the main menu, etc...
The first color is always black. Additionally some colors are reserved for special effects in dungeon:
* Caves (1-31): lava flow
* Hell (1-31): chaos/boiling
* Nest (1-31): acid lakes
* Crypt (1-31): lava flow

### Unique palettes
* credits
* cutscenes

Specific screens have completely unique palettes. This means the whole palette is used to draw the screen (in turn the mouse is not shown).

## Dungeon files
Setmaps and map-fragments ([DUN-files](https://github.com/pionere/d1-file-formats/blob/master/PC-Mac/DUN.md)) can have two versions to support map modifications during game-play. In this case the content of first map is mostly ignored except for the tiles and its protections. The second file must contain the subtile-protections, the monsters and the objects.

## Upscaled assets
The game can be compiled with e.g. `ASSET_MPL=2` parameter to support high definition assets. In this case the game requires an additional mpq file (e.g. `devilx_hd2.mpq`) containing the [high definition assets](https://github.com/pionere/devilutionX/blob/master/Packaging/resources/hdfiles.txt).

The original assets might be upscaled using [GUI Tools](https://github.com/pionere/d1-graphics-tool/releases), [Converters(C++)](https://github.com/pionere/devilutionX/tree/master/tools) or you might create/download them yourself.

The format of the high definition assets are the same as the original ones, except for the MIN files and their corresponding CEL files:
1. The `{CEL FRAME REFERENCE}` in the MIN files do not contain the `{CEL FRAME TYPE}`. The frame type is defined in the corresponding CEL files, where the first BYTE of the `{CEL FRAME DATA}` is the `{CEL FRAME TYPE}`. 
2. In the original MINs the micros are lines (pairs) from top to bottom. In case of high definition assets the lines are multiple (2 * n) micros and listed from bottom to top.
3. In the original assets the size of the sub-tiles (block size) varies depending on the dungeon type, the block size in the MIN files of the high definition assets is always the same (8 * 2 * n * n).

Steps to use upscaled assets:
1. extract base mpqs to a temporary folder (`folderA`)
2. extract devilx.mpq to `folderA`
3. upscale the assets in `folderA` with [GUI Tools](https://github.com/pionere/d1-graphics-tool/releases) setting the game's folder as a destination
4. use the patcher to:
  * patch the non-upscaled files
  * merge the assets either to a single MPQ or just into the `devilx_hdX.mpq`