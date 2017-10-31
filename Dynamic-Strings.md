Dynamic isn't so dynamic when it comes to strings. The first time a string member is set, the length is defined.

```
Dynamic object as Dynamic();
object.SetString("someString");
```

The above example sets the members length to 9. As a consiquence the members length is unable to change.

Later on I might do something like this.

```
object.SetString("someString123");
```