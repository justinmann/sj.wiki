* heap alloc
	* if returned from function, but not this
	* if stored in parent

* ref counting
	* retain if stored
	* retain if returned
	* release old value for mutable store
	* release local vars at end of function
	* release returned values at end of function
	* release function var on destructor

* array grow
* fix throw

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
* interface
* map
* stream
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
