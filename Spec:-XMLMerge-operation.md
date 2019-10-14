```xml
<XMLMerge>
	<SourceFile>ommeldata/magic_numbers.xml</SourceFile>
	<TargetFile>data/magic_numbers.xml</TargetFile>
</XMLMerge>
```

* `SourceFile` - string - path to the mod file being copied
* `TargetFile` - string (optional) - the path to copy to, if not present, the appropriate game path equivalent to `SourceFile` will be used (e.g. `ommeldata/scripts/director_init.lua` -> `data/scripts/director_init.lua`)

### Behavior

The XMLMerge operation tries to intelligently merge two XML files. Children with element names that do not exist in the target file but do in the source file will be added. If a child that is mentioned in the source file also exists in the target file, only one element will remain with merged attributes (but other children of that same type will simply be added). 

### Detailed Behavior

Every element is merged by this operation in 3 phases:

1. Simultaneous/Attribute merging
2. Target copying
3. Patch copying

To describe how it works, it's important to first know what counts as a "match". An element is matched if it's element name (the tag name, e.g. `Entity`) is the same as the other element. Additionally, if the patch element has `MATCH_` attributes (see below), all of those attributes will need to have the specified values in the original element for it to match.

The first step is the most important. Elements in the target file are iterated and the merger tries to find a *matching* element in the source file (see above for what counts as a match). If one is found, the attributes are copied from both of the elements (target file's first, meaning that the source file's attributes will override them). All children of the matching element are then ran through this same merge process. Note that if the matching node from the source file has a `DELETE="1"` attribute, the merger will completely skip this node and it will not be emitted. This allows you to easily remove elements from the target file by simply using the attribute on matching elements in the source file.

If the merger reaches the end of the target file **OR** the end of the source file, the first step is terminated and the next one begins. This also happens if the merger hits a node with the special type `APPEND` - it will terminate the first step and skip emitting that node.

In the second step, the merger makes up for any elements from the target file that did not make it in the first step. This will happen if it runs out of elements in the source file. All remaining elements of the target file are simply added to the children of the current node that is being merged. Once all are copied, this step ends.

In the third step, the merger makes up for any elements from the *source* file that did not make it - that is, elements that did not match. While this will happen if you format your source file incorrectly (and what you tried to match against isn't found), but the primary purpose is to allow for adding elements. All remaining elements from the source file are added to the list of children, with the notable exception of elements with `DELETE="1"` attributes (in other words, an element with a `DELETE="1"` attribute will **never** be emitted, even if it didn't match against any node in the target file and didn't actually end up removing anything).

Below is an example of the various behaviors in action:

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