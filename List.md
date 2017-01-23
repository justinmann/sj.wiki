### Not working yet

Create a list
```
[1, 2, 3]
```

Add to a list
```
l : [1, 2, 3]
l.add(4)
```

Iterate over list
```
l : [1, 2, 3]
total = 0
l.each(^(i'int) {
	total += i
})
```

List is built on top a low-level array, that can be used but should generally be ignored.
```
a : array(1)
a.set(0, a.get(1))
// or
a[0] = a[0]
```
