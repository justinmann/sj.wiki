* local vs parent

* no include outside of global

* try nested include

* use [] for list instead of array

* string
```
a : "hello"
a[0]
a[1] = 'c'
```

* heap alloc
* ref counting
* array grow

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

# Future
* interface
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
