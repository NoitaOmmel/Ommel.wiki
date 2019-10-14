It might be desirable to export some variables that your mod's data uses into a single file. This is especially useful in the case of XML files or shaders, as there is currently no nice way to supply them arguments through the Lua API at runtime. Thankfully, Ommel has such a feature called placeholders. Placeholders are a simple way to do string replacement on files automatically. To enable them you have to add `strings="1"` to your `OmmelMod` element (in `ommel.xml`):

```xml
<OmmelMod strings="1">
    <!-- Operations... -->
</OmmelMod>
```

Once you've enabled string replacement, every operation can have a `Placeholders` element inside it that itself is a list of `Placeholder` elements specifying keys. For example:

```xml
<Overwrite>
    <SourceFile>ommeldata/shaders/post_final.frag</SourceFile>
    <Placeholders file="options.xml">
        <Placeholder key="dither" />
        <Placeholder key="hiq" />
    </Placeholders>
</Overwrite>
```

The `file` attribute of the `Placeholders` element specifies the file from which values will be read. Note that this file is local to the mod directory (not `ommeldata`), as config files are best put in the same folder as the `ommel.xml`/`mod.xml` files for easy access.

The `options.xml` file itself (or whatever you chose to call it) has a similar format to the `Placeholders` element in an operation, except that it is missing the `file` attribute and has extra `value` attributes on each `Placeholder`:

```xml
<Placeholders>
	<Placeholder key="dither" value="true" />
	<Placeholder key="hiq" value="true" />
	<Placeholder key="refraction" value="true" />
	<Placeholder key="lighting" value="true" />
	<Placeholder key="fog_of_war" value="true" />
	<Placeholder key="glow" value="true" />
	<Placeholder key="gamma_correction" value="true" />
	<Placeholder key="path_debug" value="true" />

	<Placeholder key="distortion_time_spd" value="10.0" />
	<Placeholder key="distortion_scale_mult1" value="50.0" />
	<Placeholder key="distortion_scale_mult2" value="0.002" />

	<Placeholder key="reflection_samples" value="50.0" />
	<Placeholder key="reflection_sample_distance" value="0.0045" />
	<Placeholder key="reflection_intensity" value="0.65" />

	<Placeholder key="fog_foreground" value="vec4(0.6, 0.6, 0.6, 1.0)" />
	<Placeholder key="fog_background" value="vec3(0.7, 0.7, 0.7)" />
	<Placeholder key="noise_tex_size" value="vec2(1024.0, 1024.0)" />
	<Placeholder key="extra_bright_intensity" value="0.25" />
	<Placeholder key="low_health_indicator_color" value="vec3(0.7, 0.1, 0.0)" />

	<Placeholder key="shading_bright_bits_alpha" value="0.25" />
	<Placeholder key="shading_liquid_bits_alpha" value="0.99" />

	<Placeholder key="virtual_resolution_x" value="427" />
	<Placeholder key="virtual_resolution_y" value="242" />
</Placeholders>
```

If the `Overwrite` operation above was executed, and the `options.xml` file had similar contents to the above, then what would happen is that the file would be copied into the `data/` folder first and then for each specified placeholder the `value` would be pulled out and a string replace would be done through the entire file based on the `key`.

Assuming you had the same `options.xml` content as above, and the relevant part of the shader file looked like this:

```
#if (dither == true)
#define DITHER
#endif

#if (hiq == true)
#define HIQ
#endif
```

The resulting file would look like this:

```
#if (true == true)
#define DITHER
#endif

#if (true == true)
#define HIQ
#endif
```

The redundancy here (with the `true == true`) is used just as a precaution. Don't forget that placeholders are simple string replacements, and they do not have any awareness about the format of the file.

### Making sure you don't replace the wrong things

Just replacing simple strings like `dither` could prove to be errorprone (you might end up replacing what you didn't expect and messing up the file entirely, causing it not to load or crash). You could of course use names that you hope are unique, like `@my_mod@@dither@@@` or other forms of extra junk, but that would mean the `options.xml` file would be a lot less readable.

Instead, you can make Ommel do this for you. All you have to do is specify the `placeholder_prefix` and `placeholder_suffix` appropriately on the `OmmelMod` node:

```xml
<OmmelMod strings="1" placeholder_prefix="@MY_MOD_CONFIG{" placeholder_suffix="}">
    <!-- Operations... -->
</OmmelMod>
```

With this, every placeholder will actually replace a string that is preceded by the selected prefix and followed by the selected suffix, without the need to modify the `options.xml` file or the `Placeholder`s in an operation. With the above, an operation like this:

```xml
<Overwrite>
    <SourceFile>ommeldata/shaders/post_final.frag</SourceFile>
    <Placeholders file="options.xml">
        <Placeholder key="dither" />
        <Placeholder key="hiq" />
    </Placeholders>
</Overwrite>
```

Will **not** replace the strings `dither` and `hiq` in the target file - it will actually replace the strings `@MY_MOD_CONFIG{dither}` and `@MY_MOD_CONFIG{hiq}`. It's still just string replacement, but using a prefix and suffix that will for sure cause the strings not to collide with anything in the file should make it a lot less annoying to work with.