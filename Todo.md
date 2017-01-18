* array syntax
```
a : [1, 2, 3]
a[0] = 2		// find method 'set'
a[0]			// find method 'get'
```

```
class(x : 'int) { this }
a : [class(1), class(2), class(3)]
c : a[0]
c.x
```

* dot notation on return value
```
class(x : 0) { this }
func() { class(1) }
func().x
```

* list
```
list!t(
	items = array!t(5)
	
	add(element : 't) {
		if (items.size < count) {
			items = items.grow(count * 2)
		}
		items.set(count, element)
		count = count + 1 
	}

	get(index : 'int) {
		items.get(index)
	}

	set(index : 'int, element : 't) {
		items.set(index, element)
	}
) { this }

a : list!int([1])
a.add(1)
a[0]
```

* string
```
a : "hello"
a[0]
a[1] = 'c'
```

* heap alloc
* ref counting

* lambda
```
item(x = 0) { this }

l: list!item()
l.add(item(1))
l.add(item(2))
l.each(^(i:'item) { 
	i.x = i.x + 1
})
l[0].x
```

* option type for null values
```
class(
	child : 'class?		// optional parameter
) { this }

class() { this }
t : class()			// t is type 'class
t : empty'class		// t is type 'class?
t.isEmpty()			// returns true
t.get() 			// throws ValueIsEmpty exception
```

* derived class
```
b() { this }
a#b() { this }
```

* interface

# Future
* map
* stream
* llvm optimization
* catch variable
```
f() {
	
} catch {
	_ as int
}
```
* uncatchable exception
```
f() {
	die "foo"
} catch { }
```
* private var
* security for "scripting" version
