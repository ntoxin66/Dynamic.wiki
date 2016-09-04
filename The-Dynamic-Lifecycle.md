At it's deepest level, Dynamic is an [ArrayList](http://sourcemod.net/new-api/adt_array/ArrayList) where each cell is a unique Dynamic object instance.

`Dynamic dynamic = Dynamic();`

When we initialise a Dynamic methodmap as above, the dynamic variable represents an integer for it's index in the master ArrayList Collection.

`PrintToChatAll("%d", dynamic);`