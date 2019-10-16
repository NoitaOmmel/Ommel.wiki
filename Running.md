### Ommel/Mod

Since 0.1.11, the best way to launch Ommel is through [OmmelMod](https://modworkshop.net/mydownloads.php?action=view_down&did=25742) (also available here on [GitHub](https://github.com/NoitaOmmel/OmmelMod)). This is a plug-and-play and completely automatic (with the exception of Linux/Mac) solution for using Ommel. Simply download it, insert it into the `mods` folder alongside all other mods including Ommel-enabled mods, and run the game. You will have to open up the mod manager from the settings and turn on Ommel, then restart the game with mods active.

### Linux/Mac

If you are running the game through Wine, the Windows Mono installation will likely manage to run Ommel. However, there appears to be a bug (at the very least in the latest Proton version) which effectively means that you will never get auto-updates or any features that request information from the internet (TLS issue). To aid with this, you can set the `OMMEL_UNIX` environment variable to `1` and the `OMMEL_APPDATA_PATH` variable to the path of the `Nolla_Games_Noita` folder when running Noita. Here's an example that you can insert into the Steam launch options:

```bash
env OMMEL_UNIX=1 OMMEL_APPDATA_PATH=/home/USERNAME/.steam/steam/steamapps/compatdata/881100/pfx/drive_c/users/steamuser/AppData/LocalLow/Nolla_Games_Noita/ %command%
```

Make sure to replace `USERNAME` with your username. When Ommel/Mod loads and sees these env variables, it will run Ommel through your system's native Mono instead of the Windows one, working around whatever bug prevents TLS connections from working correctly and giving you a functional autoupdate system.