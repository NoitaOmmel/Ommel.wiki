Ommel tries to work together with the actual Noita API as much as possible. It understands the layout of the mods folder, your mod manager settings and other factors.

Ommel will look in the `mods` folder for mods that have an extra `ommel.xml` file next to their `mod.xml` file. Any mods that don't fit will be ignored and left alone. This `ommel.xml` file is nothing more than a list of various operations to execute on the game's data.

# Unpacking assets (data.wak)

When you run Ommel for the first time, no matter whether you have any Ommel-enabled mods, the program will check the state of your `data` folder. If it finds out that data.wak has already been unpacked (for example, using the `-wizard_unpak` game option or the various third party unpackers) and deleted, it will happily go along with what's there, unable to know which files in the folder actually came from the archive. However, if the file is still present, it will immediately start the process of extracting the files in the archive. The files that are unpacked will be tracked in a file called `extractinfo.txt`.

You might ask yourself what the point of tracking the files is. Well, Ommel uses the presence of data.wak as a way to tell if the game was updated or not - for example, if an update is pushed through Steam and installed on your computer, all files that the game includes in its distribution will be reinstated, including data.wak. Armed with the awareness of which files were extracted from the archive, Ommel will see the fact that data.wak is back, it will delete all the files previously unpacked from it and it will start the process of unpacking the file again, deleting it afterwards. It will still do this if the files have been unpacked with a different utility, but it will not delete any files first (which means that if certain files stop being included in data.wak, they might be left over).

# Loading mods

Ommel respects the load order of mods set through the ingame mod manager, as well as the enabled/disabled state. It will go through each enabled mod folder and look for the previously mentioned `ommel.xml` file. If a mod with that file is found, the actual execution of operations will begin.

`ommel.xml` is a simple XML file specifying some details for the stitcher and a list of file operations. It looks a bit like this:

```xml
<OmmelMod>
	<Copy>
		<SourceFile>ommeldata/my_mod/lidl_fps.xml</SourceFile>
	</Copy>
	<Copy>
		<SourceFile>ommeldata/my_mod/lidl_fps.lua</SourceFile>
	</Copy>
</OmmelMod>
```

The above file specifies two copy operations, copying two files into the `data` folder. Note the use of `ommeldata` - because the game uses the `data` folder of a mod for a different purpose (simple overwriting of files), Ommel can't use it for its purpose. To work around this, Ommel treats the `ommeldata` folder as if was an alias to the game's real `data` folder. We don't have to specify a `TargetFile`, because if we don't Ommel will simply copy our source file and swap out the `ommeldata/` folder for the `data/` folder.

TODO.