At it's deepest level, Dynamic is an [ArrayList](http://sourcemod.net/new-api/adt_array/ArrayList) where each index is a Dynamic instance.

`Dynamic dynamic = Dynamic();`

When we initialise a Dynamic instance as above, the dynamic variable represents an integer for it's index in the master ArrayList Collection. If you ever wanted to know the index you could do something like.

`PrintToChatAll("> dynamic=%d", dynamic);`

Each initialised Dynamic instance requires at least two [Handles](http://sourcemod.net/new-api/handles/Handle). As such, when you're finished with each Dynamic instance it's important to call .Dispose when they are no longer required.

`dynamic.Dispose();`

Failure to dispose of your Dynamic instances can result in memory leaks that may decrease server performance or cause Sourcemod to unload Dynamic for having to many open Handles.