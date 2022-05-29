

The config folder path may differ depending on OS version and security settings, but will normally be as follows:
- macOS `~/Library/Application Support/diasurgical/devilx`
- Linux `~/.local/share/diasurgical/devilx/`
- Windows `%AppData%\diasurgical\devilx`

You can specify the location by setting the `--config-dir` argument when starting the program.

By changing [diablo.ini](https://github.com/pionere/devilutionX/blob/master/Packaging/resources/diablo.ini), you can configure the game to your liking.
The options are divided into sections, where each adjustment comes with an individual description.
Setting a value outside the allowed parameters will cause the game to ignore the setting and use the built-in defaults.
The values next to the configuration entry are the defaults as the game generates the file.

[[Diablo]](#Diablo)
[[Graphics]](#Graphics)
[[Audio]](#Audio)
[[Network]](#Network)
[[GameUI]](#GameUI)
[[NetMsg]](#NetMsg)
[[Controller]](#Controller)
[[Controls]](#Controls)

# [Diablo]
### `Intro=1`
0=disabled, 1=enabled;
Enable/disable Intro cinematic.

### `Direct FileAccess=0`
0=disabled, 1=enabled;
When enabled game assets can be loaded from the game folder instead of the mpq file.

### `Game Speed=25`
25=Min, 25=Default, 50=Max;
Adjust the rate at which game events take place. Besides the max, this will also be caped by your fps.
Beware! It affects not only the player but also the monsters.

### `Grab Input=0`
0=disabled, 1=enabled;
When enabled mouse is locked to the game window.

# [Graphics]
### `Width=640`
### `Height=480`
These settings affect the game's internal resolution and determine your view area.
You can now easily change to your desired view area by changing the values.
_Note:_ This is not the same as screen resolution, see [Upscaling](#upscale1) or [Fit to Screen](#fit-to-screen1)

### `Fullscreen=1`
0=Windowed, 1=Fullscreen;
This sets the game to run in Windowed or Fullscreen.

### `Upscale=1`
0=disabled, 1=enabled;
Enable image scaling from the game's internal resolution to your monitor resolution, this also allowing for window resizing. If disabled the game will instead change your monitor resolution to match the internal Width and Height.

### `Fit to Screen=1`
0=disabled, 1=enabled;
Automatically adjust the game window to your current desktop screen aspect ratio and resolution.

### `Integer Scaling=0`
0=disabled, 1=enabled;
Scales the image using whole number pixel ratio. If `Fit to Screen` is enabled and your monitor is not a multiple of the internal resolution, the internal resolution will be expanded to commodate it. For example, 1920x1080 would result in a 2x scaling of a 960x540 view area. Or alternatively, 640x480 scaled 2x, resulting in 1280x960 with black boarders if `Fit to Screen` is disabled.

### `Scaling Quality=2`
0=nearest neighbor, 1=bilinear, 2=anisotropic;
Enables optional filters to the output image when upscaling.

### `Vertical Sync=1`
0=disabled, 1=enabled;
Forces waiting for Vertical Sync. Prevents tearing effect when drawing a frame. Disabling it can help with mouse lag on some systems.

### `FPS Limiter=1`
0=disabled, 1=enabled;
When enabled FPS is limited to avoid high CPU load. When disabled the FPS will go as high as your CPU will allow.

### `Show FPS=0`
0=disabled, 1=enabled;
When enabled an FPS counter is displayed on the top left corner.

### `Gamma Correction=100`
Min=100, Max=30;
Adjust game brightness setting the lower the number the brighter the screen.

### `Color Cycling=1`
0=disabled, 1=enabled;
Enable color cycling effect used for water, lava, and acid animation.

# [Audio]
### `Sound Volume=0`
0=Max Volume, -1600=No Sound;
Adjust sound volume.

### `Music Volume=0`
0=Max Volume, -1600=No Music;
Adjust music volume.

# [Network]
### `Bind Address=127.0.0.1`
Sets the network address of hosted games.

### `Port=6112`
Default port of hosted games.

### `Latency=80`
Expected average latency of hosted games. Only used if game was not compiled with ADAPTIVE_NETUPDATE.

# [GameUI]
### `BeltX=0` and `BeltY=343`
Set top left corner of the belt.

### `InvX=346` and `InvY=0`
Set top left corner of the inventory.

### `CharX=0` and `CharY=0`
Set top left corner of the character sheet.

### `BookX=346` and `BookY=0`
Set top left corner of the skill book.

### `TeamX=0` and `TeamY=343`
Set top left corner of the teams list.

### `QuestX=0` and `QuestY=0`
Set top left corner of the quests list.

# [NetMsg]
### `QuickMsg00=I need help! Come Here!`
Sets the message sent when the quick-message button (F5 by default) is pressed.

### `QuickMsg01=Follow me.`
Sets the message sent when the quick-message button (F6 by default) is pressed.

### `QuickMsg02=Here's something for you.`
Sets the message sent when the quick-message button (F7 by default) is pressed.

### `QuickMsg03=Now you DIE!`
Sets the message sent when the quick-message button (F8 by default) is pressed.

# [Controller]
### `sdl2_controller_mapping=`
If you have a specific SDL_CONTROLLERCONFIG mapping, you can set it here.

### `dpad_hotkeys=0`
Enable Dpad hotkeys.

### `switch_potions_and_clicks=0`
Swap shoulder button mode.

### `enable_second_touchscreen=1`
Enable rear touchpad.

# [Controls]
### `Button01=1`
Map left-mouse click to the primary action (attack, move, etc...).
### `Button02=2`
Map right-mouse click to the secondary action (attack, move, etc...).  
### ...  
### `ButtonFF=`
See details in [diablo.ini](https://github.com/pionere/devilutionX/blob/master/Packaging/resources/diablo.ini)
