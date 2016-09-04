At it's deepest level, Dynamic is an [ArrayList](http://sourcemod.net/new-api/adt_array/ArrayList) where each index is a Dynamic instance.

```
Dynamic dynamic = Dynamic();
```

When we initialise a Dynamic instance as above, the dynamic variable represents an integer for it's index in the master ArrayList Collection. If you ever wanted to know the index you could do something like.

```
PrintToChatAll("> dynamic=%d", dynamic);
```

To check if a Dynamic instance is valid (not disposed) you can use the IsValid property.

```
if (dynamic.IsValid)
{
	// To something
}
```

Each initialised Dynamic instance requires at least two [Handles](http://sourcemod.net/new-api/handles/Handle). One for a [StringMap](http://sourcemod.net/new-api/adt_trie/StringMap) for membername lookups and another for an [ArrayList](http://sourcemod.net/new-api/adt_array/ArrayList) where your data is stored. As such, it's important to dispose every Dynamic instance when your done with it to free these Handles.

```
dynamic.Dispose();
```

Failure to dispose of your Dynamic instances can result in instance leaks that may decrease server performance or cause Sourcemod to unload Dynamic for having to many open Handles.