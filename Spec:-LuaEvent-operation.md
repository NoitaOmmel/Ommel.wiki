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

### Event Types
* `init` - Will execute your script before the game runs its first Lua script. `TargetFile` is ignored if this event is used.
* `top` - Will execute your script when the `TargetFile` script is ran, before any code from the file.
* `enter` - Will execute your script when the `TargetFile` script is ran, after all calls to `dofile`.
* `leave` - Will execute your script after the entirety of the `TargetFile` script is ran.