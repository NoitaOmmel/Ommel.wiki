```xml
<Copy>
	<SourceFile>ommeldata/my_mod/my_mod.lua</SourceFile>
	<TargetFile>data/my_mod/my_mod.lua</TargetFile>
</Copy>
```

* `SourceFile` - string - path to the mod file being copied
* `TargetFile` - string (optional) - the path to copy to, if not present, the appropriate game path equivalent to `SourceFile` will be used (e.g. `ommeldata/scripts/director_init.lua` -> `data/scripts/director_init.lua`)

Note: This operation does not allow you to overwrite files, only insert new ones.