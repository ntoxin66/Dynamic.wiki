At it's deepest level, Dynamic is an [ArrayList](http://sourcemod.net/new-api/adt_array/ArrayList) where each index is a Dynamic instance.

`Dynamic dynamic = Dynamic();`

When we initialise a Dynamic instance as above, the dynamic variable represents an integer for it's index in the master ArrayList Collection. If you ever wanted to know the index you could do something like.

`PrintToChatAll("> dynamic=%d", dynamic);`

Each Dynamic instance requires at least two [Handles](http://sourcemod.net/new-api/handles/Handle). As such, when you're finished with each Dynamic instance it's important to Dispose of each Dynamic instance you create when you no longer require it.

`dynamic.Dispose();`