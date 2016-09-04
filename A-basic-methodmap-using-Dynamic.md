Dynamic has a large focus on bringing structures to sourcepawn. As such, inheriting Dynamic into a methodmap gives you a way to define data structures which manage their own memory.

Lets start off by making an empty methodmap named `MyPluginPlayerInfo` which inherits `Dynamic`.

```
methodmap MyPluginPlayerInfo < Dynamic
{
}
```

Lets go ahead and create an initialiser.

```
methodmap MyPluginPlayerInfo < Dynamic
{
	public MyPluginPlayerInfo()
	{
		Dynamic playerinfo = Dynamic();
		return view_as<MyPluginPlayerInfo>(playerinfo);
	}
}
```

Because `MyPluginPlayerInfo` inherits `Dynamic`, it's initialiser needs to create an actual `Dynamic` instance and return this as the pointer. This means the inherited properties and functions from `Dynamic` are accessible via `MyPluginPlayerInfo` instances.

Now that our `MyPluginPlayerInfo` methodmap is all wired up with Dynamic we can set some properties.

```
	property int Points
	{
		public get()
		{
			return this.GetInt("Points");
		}
		public set(int value)
		{
			this.SetInt("Points", value);
		}
	}
	
	property float KDR
	{
		public get()
		{
			return this.GetFloat("KDR");
		}
		public set(float value)
		{
			this.SetFloat("KDR", value);
		}
	}
	
	property int Rank
	{
		public get()
		{
			return this.GetInt("Rank");
		}
		public set(int value)
		{
			this.SetInt("Rank", value);
		}
	}
```