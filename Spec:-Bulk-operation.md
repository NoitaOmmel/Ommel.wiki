```xml
<Bulk>
	<Mode>Permutations</Mode>

	<SourceFile>ommeldata/some/file</SourceFile>
	<SourceFiles>
		<SourceFile>ommeldata/some/file1</SourceFile>
		<SourceFile>ommeldata/some/file2</SourceFile>
	</SourceFile>
	<SourceFilePattern>ommeldata/.*\.lua</SourceFilePattern>

	<TargetFile>data/some/file</TargetFile>
	<TargetFiles>
		<TargetFile>data/some/file1</TargetFile>
		<TargetFile>data/some/file2</TargetFile>
	</TargetFiles>
	<TargetFilePattern>data/.*\.lua</TargetFilePattern>

	<TargetFileExceptionRules>
		<TargetFileExceptionRule>data/temp/.*</TargetFileExceptionRule>
		<TargetFileExceptionRule>data/scripts/props/pressure_plate.lua</TargetFileExceptionRule>
	</TargetFileExceptionRules>

	<Operations>
		<Overwrite />
		<LuaEvent>
			<Event>top</Event>
		</LuaEvent>
	</Operations>
</Copy>
```

* `Mode` - operating mode, see below
* `SourceFile` - path to a single source file  
  `SourceFiles` - multiple paths to source files  
  `SourceFilePatterns` - regex to select source files
* `TargetFile` - path to a single target file  
  `TargetFiles` - multiple paths to target files  
  `TargetFilePatterns` - regex to select target files
* `TargetFileExceptionRules` - a list of regex patterns; if a target file matches against any of these, it will not be used
* `Operations` - a list of file operations

Note: `SourceFile`, `SourceFiles` and `SourceFilePattern` are exclusive, same with `TargetFile`. `TargetFiles` and `TargetFilePattern`. You should specify at most only one of each.

The `Bulk` operation allows running any operation on multiple files in an easy to specify manner that doesn't require copy pasting or generation of `ommel.xml`.

Each `Bulk` operation must at least specify a source file and a single operation:

```xml
<Bulk>
	<SourceFile>ommeldata/my_file.xml</SourceFile>

	<Operations>
		<XMLMerge />
	</Operations>
</Bulk>
```

However, the usability of this is quite limited. The true power of Bulk comes from the `Files` and `Patterns` variants of the usual `SourceFile` and `TargetFile` options. Every single operation specified in `Operations` will be ran in order, and for each operation, every possible combination of source file and target file will be created and passed to its SourceFile and TargetFile fields.

Here's an example that should better demonstrate this:
```xml
<Bulk>
	<SourceFiles>
		<SourceFile>ommeldata/file1.xml</SourceFile>
		<SourceFile>ommeldata/file2.xml</SourceFile>
	</SourceFiles>
	<TargetFiles>
		<TargetFile>data/file1.xml</TargetFile>
		<TargetFile>data/file2.xml</TargetFile>
	</TargetFiles>
	<Operations>
		<XMLMerge />
	</Operations>
</Bulk>
```

The operation above will run 4 `XMLMerge` operations:

* Source: `ommeldata/file1.xml`, Target: `data/file1.xml`
* Source: `ommeldata/file1.xml`, Target: `data/file2.xml`
* Source: `ommeldata/file2.xml`, Target: `data/file1.xml`
* Source: `ommeldata/file2.xml`, Target: `data/file2.xml`

### Regex Patterns

As opposed to listing all the files by name, you can also use regex to match files through `SourceFilePattern` and `TargetFilePattern`:

```xml
<Bulk>
	<SourceFilePattern>ommeldata/.*\.xml</SourceFilePattern>
	<TargetFilePattern>data/.*\.xml</TargetFilePattern>
	<Operations>
		<XMLMerge />
	</Operations>
</Bulk>
```

This will call XMLMerge for every permutation of every XML file in the mod and installed in the game. Do however keep in mind two things:

* This will include XML files added by mods before your mod was loaded
* This will call XMLMerge for every **permutation**, meaning every source file will get called with every target file and vice versa

The second point is the biggest issue (especially in something like XMLMerge, where this would end up ruining every XML file by just merging all your files into them). To help with it, you can change the mode that Bulk operates on.

### Modes

There are currently two modes available for Bulk - `Permutations` and `OneToOne`. You can specify them using the `Mode` element, like so:

```xml
<Bulk>
	<Mode>OneToOne</Mode>

	<!-- ... -->
</Bulk>
```

`Permutations` is the default mode and it will run every single specified operation with every single permutation of source and target files. In other words, if fed source files `X`,`Y` and target files `A`,`B`, four operations will run - `X,A`, `X,B`, `Y,A` and `Y,B`.

The other mode, `OneToOne`, will run every single specified operation with 1-1 combinations of source and target files - that is, given sources `X`,`Y` and targets `A`,`B`, two operations will run - `X,A` and `Y,B`. If you use this mode, you will have to match up the list of source files to the list of target files (which will most likely mean you'll be forced to use `SourceFiles` and `TargetFiles`).

### Exception Rules

You can use the `TargetExceptionRules` element to blacklist certain files (even if they are matched by `TargetFilePattern`). For example:

```xml
<Bulk>
	<SourceFile>ommeldata/my_inject.lua</SourceFile>
	<TargetFilePattern>data/.*\.lua</TargetFilePattern>

        <TargetExceptionRules>
                <TargetExceptionRule>data/scripts/props/pressure_plate.lua</TargetExceptionRule>
                <TargetExceptionRule>data/temp/.*</TargetExceptionRule>
                <TargetExceptionRule>data/scripts/gun/procedural/wand_petri.lua</TargetExceptionRule>
        </TargetExceptionRules>

	<Operations>
		<LuaEvent>
			<Event>top</Event>
		</LuaEvent>
	</Operations>
</Bulk>
```

This is especially useful in cases such as the above, where certain files would cause the mod to error due to the fact that they are invalid unused Lua scripts.

### Operations

The elements inside the `Operations` list are actual operation objects, therefore you can specify arguments to operations that take them (such as `TextInsert`):

```xml
<Bulk>
	<SourceFile>ommeldata/insert.txt</SourceFile>
	<TargetFilePattern>data/.*\.txt</TargetFilePattern>

	<Operations>
		<TextInsert>
			<Line>5</Line>
		</TextInsert>
	</Operations>
</Bulk>
```

`TargetFile` and `SourceFile` options in these operations will simply be ignored (overridden) by the Bulk operation.

You can also of course insert more than one operation to be ran against the same source and target files, though that has quite niche use cases.