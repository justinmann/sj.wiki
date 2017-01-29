* debug output
* debug check stack ref count
* enter/leave func debug call
* debug too many releases
* debug too many retains

* string destructor
* array grow
* fix throw
* optimize this return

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

* interface


# Future
* map
* stream
* weak pointer
* llvm optimization
* derived class ??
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
