```xml
<Overwrite>

	<SourceFile>ommeldata/scripts/director_init.lua</SourceFile>
	<TargetFile>data/scripts/director_init.lua</TargetFile>
</Overwrite>
```

* `SourceFile` - string - path to the mod file being copied
* `TargetFile` - string (optional) - the path to copy to, if not present, the appropriate game path equivalent to `SourceFile` will be used (e.g. `ommeldata/scripts/director_init.lua` -> `data/scripts/director_init.lua`)