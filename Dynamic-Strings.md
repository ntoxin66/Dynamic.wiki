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

This will still be "someString