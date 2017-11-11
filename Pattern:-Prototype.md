All objects can be serialized and deserialized in SJ, so a trivial implementation of the prototype pattern is to use the built-in clone function:
```
a: class()
b: clone(a)
```

