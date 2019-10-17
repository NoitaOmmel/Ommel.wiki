```xml
<Message>
	<Flag>MY_MOD_LOADED_AT_LEAST_ONCE</Flag>
	<Content>Note - it might take a while for this mod to load. Don't worry though - it's not frozen, and it will eventually finish its job! Next time you launch the game, it will load much faster.</Content>
</Message>
```

* `Flag` (optional) - string flag; if this is used, the message will only appear once
* `Content` - content of the message box

This operation prints a message to the user. It might be useful for mods that take a very long time to stitch.