```xml
<XMLMerge>
	<SourceFile>ommeldata/magic_numbers.xml</SourceFile>
	<TargetFile>data/magic_numbers.xml</TargetFile>
</XMLMerge>
```

* `SourceFile` - string - path to the mod file being copied
* `TargetFile` - string (optional) - the path to copy to, if not present, the appropriate game path equivalent to `SourceFile` will be used (e.g. `ommeldata/scripts/director_init.lua` -> `data/scripts/director_init.lua`)

### Behaviour

The XMLMerge operation tries to intelligently merge two XML files. Children with element names that do not exist in the target file but do in the source file will be added. If a child that is mentioned in the source file also exists in the target file, only one element will remain with merged attributes (but other children of that same type will simply be added). It's somewhat hard to explain this behavior, so the best way to check it out is to just play around with it.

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

### Example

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