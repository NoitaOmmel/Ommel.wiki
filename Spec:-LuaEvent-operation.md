```xml
<LuaEvent>
	<SourceFile>ommeldata/inject/my_script.lua</SourceFile>
	<TargetFile>data/scripts/director_init.lua</TargetFile>
	<Event>enter</Event>
</LuaEvent>
```
* `SourceFile` - string - path to the mod file being copied
* `TargetFile` - string (optional) - the path to copy to, if not present, the appropriate game path equivalent to `SourceFile` will be used (e.g. `ommeldata/scripts/director_init.lua` -> `data/scripts/director_init.lua`)
* `Event` - string - the name of the event

### Event types
* `init` - Will execute your script before the first Lua script that the game normally runs is ran. `TargetFile` is ignored in this event.
* `enter` - Will execute your script when the `TargetFile` script is ran, after all calls to `dofile`.
* `leave` - Will execute your script after the entirety of the `TargetFile` script is ran.