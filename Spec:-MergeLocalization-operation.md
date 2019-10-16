```xml
<MergeLocalization>
	<SourceFile>ommeldata/loc/my_loc.xml</SourceFile>
</MergeLocalization>
```

* `SourceFile` - string - path to the localization file (see below)

Merges localizations loaded from neatly formatted XML files into the file that the game uses (`data/translations/common.csv`). Use it to be able to translate your mods easily and be able to use placeholders in your Lua scripts just like the game does, without ever having to touch the ugly CSV translation file.

### Localization Format

The file that `SourceFile` points to should look like a little like this:

```xml
<Localization>
	<Text key="my_key">
		<Language lang="en" value="English!" />
		<Language lang="de" value="German!" />
		<Language lang="jp" value="Japanese!" />
	</Text>
</Localization>
```

Each `Text` element is a key (think of it as a variable name). Each `Text` element has a list of `Language` elements that specify what the text should say for a particular language. Of course you can have multiple `Text` elements in your localization file.

You can also use `MergeLocalization` to modify existing translations:

```xml
<Localization>
        <Text key="booktitle00">
                <Language lang="en" value="Changed!" />
        </Text>
</Localization>
```

### Language Keys

Below are the currently available languages in the game:

* en (English)
* ru (Russian)
* pt-br (Portuguese)
* es-es (Spanish)
* de (German)
* fr-fr (French)
* zh-cn (Chinese)
* jp (Japanese)
* ko (Korean)
* fi-es (Suomi)