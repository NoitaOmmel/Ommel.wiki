```xml
<XMLMerge>
	<SourceFile>ommeldata/magic_numbers.xml</SourceFile>
	<TargetFile>data/magic_numbers.xml</TargetFile>
</XMLMerge>
```

* `SourceFile` - string - path to the mod file being copied
* `TargetFile` - string (optional) - the path to copy to, if not present, the appropriate game path equivalent to `SourceFile` will be used (e.g. `ommeldata/scripts/director_init.lua` -> `data/scripts/director_init.lua`)

### Behaviour

The XMLMerge operation tries to intelligently merge two XML files. Children with element names that do not exist in the target file but do in the source file will be added. If a child that is mentioned in the source file also exists in the target file, only one element will remain with merged attributes (but other children of that same type will simply be added). It's somewhat hard to explain this behavior, so the best way to check it out is to just play around with it. Here's an example:

```xml
<MagicNumbers
	VIRTUAL_RESOLUTION_X = "123"
	VIRTUAL_RESOLUTION_Y = "123"
/>
```

This file, if merged with `data/magic_numbers.xml`, will yield a single `MagicNumber` element with all the original properties of the target file except for `VIRTUAL_RESOLUTION_X` and `..._Y` which will be correctly copied over from the source file.

Another example is:

```xml
<a>
  <b a="1"></b>
  <b c="2"></b>
  <c x="1"></c>
<a>
```

If this file was merged with this file:

```xml
<a>
  <b c="3"></b>
  <c x="2"></c>
</a>
```

Will yield a result like this:

```xml
<a>
        <b a="1" c="3" />
        <b c="2" />
        <c x="2" />
</a>
```

However, if instead merged with this file:

```xml
<a>
  <b />
  <b c="3"></b>
  <c x="2"></c>
</a>
```
The result is

```xml
<a>
        <b a="1" />
        <b c="3" />
        <c x="2" />
</a>
```

### Forcing Appends

XMLMerge prefers to modify existing elements instead of adding them. What this means is that an XML like this:

```xml
<Materials>
  <CellData test="abc" />
</Materials>
```

Will not add a new `CellData` entry to the `Materials` list of materials.xml - it will instead add a `test="abc"` attribute to the first CellData. It's very easy to change this behavior - all you have to do is add the `APPEND` special element when you want to terminate the search for existing elements and make sure Ommel starts just appending them. Example:

```xml
<Materials>
  <APPEND />
  <CellData test="abc" />
</Materials>
```

Something like this also works (it will add `abc="123"` to the first existing element and add a new element):

```xml
<Materials>
  <CellData abc="123" />
  <APPEND />
  <CellData test="abc" />
</Materials>
```

### Deleting elements

You can delete any element using the special `DELETE="1"` attribute. Simply put, if an element was to be picked for merging of attributes or children and it has this attribute, no element will be emitted.

Example:

```xml
<Materials>
  <CellData />
  <CellData DELETE="1" />
</Materials>
```

This will delete the second `CellData` element in the materials.xml file.

### Matching

Sometimes it can be cumbersome to insert many preceding elements of the same type just to make sure XMLMerge picks the right one. To aid with this, you can use special `MATCH_` attributes, like this:

```xml
<Entity>
	<Entity MATCH_name="inventory_quick">
		<Entity />
		<Entity />
		<Entity DELETE="1" />
	</Entity>
</Entity>
```

The effect of this when applied to `data/entities/player.xml` is that the third item from the inventory will not be spawned in on a new run. To match using the special attribute, simply add an attribute with the name of the property that you want to match against and then set the value to what you want it to be. The above file completely skips over a lot of unrelated `Entity` elements until it finds one with a `name` attribute set to `inventory_quick`.

You can combine more than 1 `MATCH_` attribute in one element and they will all need to be equal for the element to be selected.