```xml
<TextInsert>
	<SourceFile>ommeldata/my_credits.txt</SourceFile>
	<TargetFile>data/credits.txt</TargetFile>
	<Line>1</Line>
	<Offset>0</Offset>
</TextInsert>
```
* `SourceFile` - string - path to the mod file being copied
* `TargetFile` - string (optional) - the path to copy to, if not present, the appropriate game path equivalent to `SourceFile` will be used (e.g. `ommeldata/scripts/director_init.lua` -> `data/scripts/director_init.lua`)
* `Line` - int (1+) - The line to insert this file at
* `Offset` - int - The byte offset to insert this file at

Note: You must provide at least one of the two `Line` and `Offset` options. You cannot use both.