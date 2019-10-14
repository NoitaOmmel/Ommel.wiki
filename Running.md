The most verbose way to launch Ommel is like this:

```bash
Ommel.exe -noita-path "PATH/TO/NOITA/DIR" -noita-appdata-path "PATH/TO/NOLLA_GAMES_NOITA/FOLDER" -exe "PATH/TO/EXECUTABLE" -args "COMMANDLINE ARGS"
```

On Windows, it should be enough to run it like this:
```bash
Ommel.exe -noita-path "PATH/TO/NOITA/DIR"
```

On other platforms, you can use the `-exe` and `-args` options to run Wine (pretty large example):

```bash
mono ~/Projects/C#/Ommel/bin/Debug/Ommel.exe -noita-path '/home/zatherz/.local/share/noitawine/drive_c/Noita/' -noita-appdata-path '/home/zatherz/.local/share/noitawine/drive_c/users/zatherz/AppData/LocalLow/Nolla_Games_Noita' -extra-checks -exe env -args 'LIBGL_SHOW_FPS=true MESA_GLX_DEPTH_BITS=1024 WINEESYNC=1 WINEFSYNC=1 MESA_EXTENSION_MAX_YEAR=2003 MESA_NO_ERROR=1 vblank_mode=0 WINEPREFIX=/home/zatherz/.local/share/noitawine WINEARCH=win32 WINEPATH=/home/zatherz/.local/share/noitawine/drive_c/Noita mesa_glthread=true /home/zatherz/.local/share/lutris/runners/wine/lutris-4.16-x86_64/bin/wine noita.exe'
```

If you run this (and provide valid paths), everything should be done automatically for you. Once all the mods are stitched, the game will run (this is what the `-exe` and `-args` were for). If an error happens or something that could cause an error later is found, you will be informed in a message box.

### Updating

Since 0.1.8, Ommel can update itself at the press of a button. A message box will pop up if a new version is detected and all you should have to do is just click OK.

### Steam

If you want to make launching Noita from Steam run Ommel for you, simply insert the command into the "Launch Options" prompt in the game's Properties. You can unpack the release into your Noita folder (say, into a folder called `ommel`) and then insert this:

```
"C:\Program Files (x86)\Steam\steamapps\common\Noita\ommel\Ommel.exe" -noita-path "C:\Program Files (x86)\Steam\steamapps\common\Noita" %command%
```

You might need to change the paths if you have the game installed in a non-standard location. Without any Ommel-enabled mods, the program will act as an elaborate way to launch the game, but it will do its job the moment it sees any such mod enabled.

If you're wondering, the `%command%` there does absolutely nothing for Ommel - its only purpose is to make Steam realize that you're not just passing options to noita.exe (like `-windowed`) but that you actually want to run a different program.

### Important note about restarting the game

Since Noita restarts itself when you click the "reload game with mods active" button in the mod manager, it will not trigger Ommel to stitch mods. You might have to close the game yourself and then restart it through Ommel for this to happen.