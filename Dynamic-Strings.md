Dynamic isn't so dynamic when it comes to strings. The first time a string member is set, the length is defined for the lifetime of the member in the Dynamic instance.

```
Dynamic object as Dynamic();
object.SetString("someString");
```

The above example sets the members length to 9. As a consiquence the members length is unable to change. Any further calls to set this member with
 a length larger than 9 will have the input truncated.

```
object.SetString("someString123");
```

The above input "someString123" will truncate to "someString".

To resolve this limitation you should always parse the length paramater through any of the SetString functions on the first setter.

Below are the string setters from Dynamics... 

```

public DynamicOffset SetString(const char[] membername, const char[] value, int length=0)
public void SetStringByOffset(const DynamicOffset offset, const char[] value, int length=0)
public int PushString(const char[] value, int length=0, const char[] name="")
```
train ride to work finished... try again later lol