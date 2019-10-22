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

To describe how it works, it's important to first know what counts as a "match". An element is matched if its element name (the tag name, e.g. `Entity`) is the same as the other element. Additionally, if the patch element has `MATCH_` attributes (see below), all of those attributes will need to have the specified values in the original element for it to match.

The first step is the most important. Elements in the target file are iterated and the merger tries to find a *matching* element in the source file (see above for what counts as a match). If one is found, the attributes are copied from both of the elements (target file's first, meaning that the source file's attributes will override them). All children of the matching element are then ran through this same merge process. Note that if the matching node from the source file has a `DELETE="1"` attribute, the merger will completely skip this node and it will not be emitted. This allows you to easily remove elements from the target file by simply using the attribute on matching elements in the source file.

If the merger reaches the end of the target file **OR** the end of the source file, the first step is terminated and the next one begins. This also happens if the merger hits a node with the special type `APPEND` - it will terminate the first step and skip emitting that node.

In the second step, the merger makes up for any elements from the target file that did not make it in the first step. This will happen if it runs out of elements in the source file. All remaining elements of the target file are simply added to the children of the current node that is being merged. Once all are copied, this step ends.

In the third step, the merger makes up for any elements from the *source* file that did not make it - that is, elements that did not match. While this will happen if you format your source file incorrectly (and what you tried to match against isn't found), the primary purpose is to allow for adding elements. All remaining elements from the source file are added to the list of children, with the notable exception of elements with `DELETE="1"` attributes (in other words, an element with a `DELETE="1"` attribute will **never** be emitted, even if it didn't match against any node in the target file and didn't actually end up removing anything).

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

### Non-Destructive Modification of Attributes

There are certain attributes in the game such as the `materials_that_damage` field of a DamageModelComponent that are not just simple text values - they are actually lists, usually separated by a comma. Using just the basic replacing functionality, you would have to copy the original value, add your values to the end of the list and use that in your source file. The issues with this are clear - this will overwrite any mods that change that same attribute and requires you to keep it up to date should it change in the vanilla game in the future.

Ommel offers two special kinds of attributes - `CSVAPPEND_...` and `CSVREMOVE_...` - that allow you to add and remove from CSV (comma-separated values) lists.

In the attribute name after either `CSVAPPEND_` or `CSVREMOVE_` you want to insert the name of the original attribute that you want to change (for example, `CSVAPPEND_materials_that_damage`). As for the value, the first character **must** be the list separator (usually `,`), after which is the values to add. The reason that the first character is treated in a special manner is so that Ommel can do the right thing if for some reason the attribute you're adding to ends up empty - instead of ending up with an empty value at the start (`,abc` is two CSV values, `""` and `"abc"`), it will correctly insert it without the preceding comma.

When using `CSVREMOVE_` you can also specify the index instead of the value to search for - you do this by formatting the attribute as such:

`CSVREMOVE_attribute_name=",@2"`

The `,` there denotes the field separator, the `@` tells CSVREMOVE that what follows is the index, and then `2` is the actual index. Don't forget that the lists are zero-indexed, so the first element is `0`, the second `1` and so on.

Please note that when you use `CSVREMOVE_...` with a value (e.g. `CSVREMOVE_some_attrib=",abc"`), it will only remove the first matching entry (so if some_attrib is equal to `"abc,hi,abc"`, the result will be `"hi,abc"`).

Here is an example of a non-destructive patch that when applied to the player entity will make it take damage from a hypothetical material named `test`:

```xml
<Entity>
        <DamageModelComponent
                CSVAPPEND_materials_that_damage=",test"
                CSVAPPEND_materials_how_much_damage=",0.005"
        />
</Entity>
```

It is also possible to add multiple entries:

```xml
<Entity>
        <DamageModelComponent
                CSVAPPEND_materials_that_damage=",test,test2,test3"
                CSVAPPEND_materials_how_much_damage=",0.005,0.008,0.01"
        />
</Entity>
```

Here is an example of a non-destructive patch that will remove the ability to take damage from acid:

```xml
<Entity>
        <DamageModelComponent
                CSVREMOVE_materials_that_damage=",acid"
                CSVREMOVE_materials_how_much_damage=",0.005"
        />
</Entity>
```

**Do note** - This works because `0.005` appears only as the respective value for acid. Due to the way `CSVREMOVE_...` works (it removes the first matching element), matching values in this fashion, specifically numbers, might not end up doing what you might expect - if the value `0.005` appeared before the respective field for acid, you would end up shifting the values as it is that preceding value that would be removed and not the right one.

Here is why: Say you had two attributes with a similar relation to `materials_that_damage` and `materials_how_much_damage` (that is, every field in one has a corresponding field in the other). Say they looked like this:

```
x="a,b,c,d"
y="1,2,1,2"
```

Now, if you try to delete `c` from `x` and `1` from `y` in this fashion:

```xml
CSVREMOVE_materials_that_damage=",c"
CSVREMOVE_materials_how_much_damage=",1"
```

It might at first glance look like everything should be fine, but the actual result will be:

```
x="a,b,d"
y="2,1,2"
```

As you can see, the values for `a` and `b` are now shifted, due to the fact that the first `1` element in `y` did not correspond to `c`, it corresponded to `a`.

For situations like this, you might find it safer to remove things by specifying the index:

```xml
<Entity>
        <DamageModelComponent
                CSVREMOVE_materials_that_damage=",@0"
                CSVREMOVE_materials_how_much_damage=",@0"
        />
</Entity>
```

This does carry the risk that if for some reason `acid` were to be completely removed from the list then you would end up removing the wrong element, but that is unlikely and easy to fix (by just removing the `CSVREMOVE`s).