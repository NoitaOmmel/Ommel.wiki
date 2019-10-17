To create an Ommel mod, create a normal Noita mod with a `mod.xml`, place it in the `mods` folder and then create the secondary `ommel.xml` file. You can start out with an empty file that looks like this:
```xml
<OmmelMod>
    <!-- Operations here! -->
</OmmelMod>
```

Now you are ready to start adding operations:

* [Copy](https://github.com/NoitaOmmel/Ommel/wiki/Spec:-Copy-operation) - for adding files
* [Overwrite](https://github.com/NoitaOmmel/Ommel/wiki/Spec:-Overwrite-operation) - for overwriting files
* [TextInsert](https://github.com/NoitaOmmel/Ommel/wiki/Spec:-TextInsert-operation) - for basic insertion of a file into another file
* [LuaEvent](https://github.com/NoitaOmmel/Ommel/wiki/Spec:-LuaEvent-operation) - for basic Lua insertion
* [LuaInsert](https://github.com/NoitaOmmel/Ommel/wiki/Spec:-LuaInsert-operation) - for powerful Lua AST-based insertion
* [XMLMerge](https://github.com/NoitaOmmel/Ommel/wiki/Spec:-XMLMerge-operation) - for merging XML files
* [MergeLocalization](https://github.com/NoitaOmmel/Ommel/wiki/Spec:-MergeLocalization-operation) - for adding or modifying translations
* [Bulk](https://github.com/NoitaOmmel/Ommel/wiki/Spec:-MergeLocalization-operation) - for running bulk operations on multiple files
* [Message](https://github.com/NoitaOmmel/Ommel/wiki/Spec:-Message-operation) - for displaying the user a message