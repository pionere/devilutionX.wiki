Run the DevilutionX executable with additional parameters to change its behavior. For in-game options see [diablo.ini-guide](https://github.com/pionere/devilutionX/wiki/DevilutionX-diablo.ini-configuration-guide).

[[Help and version]](#Help)
[[Config path and files]](#ConfigDir)
[[Game options]](#Game)

# [Help]


### `-h, --help`
The game will run and show a text help screen that briefly explains the arguments and then will terminate.


### `--version`
The game will run and show a text help screen that gives the game version and then will terminate.


# [ConfigDir]


### `--data-dir`
The game will run searching for the data files (`diabdat.mpq`, `hellfire.mpq`, etc.) in the specified folder path. This argument is used for both Diablo and Hellfire. This means that if you wish to play Hellfire, its .mpq  files must be located in the same path as `diabdat.mpq`.


### `--save-dir `          
The game will run and use the specified path after the argument as a save folder. Might need to be run with administrator permissions to be able to save in the desired path.


### `--config-dir`
The game will run looking in the specified folder for the [diablo.ini](https://github.com/pionere/devilutionX/blob/master/Packaging/resources/diablo.ini) configuration file. If the file doesn’t exist one will be created. Might need administrator permissions to write in the desired folder.


# [Game]


### `-n`
The game will skip the intro videos.


### `-x`
The game will run in windowed mode.
