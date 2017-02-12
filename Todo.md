* lambda
```
func() {
	counter : 5
	l.each(^{ 
		item.x = item.x + counter
	})
}
...
each(cb : '(item : 'class)void) {
	cb(item : class(1))
}
```
```
func() {
	counter : 5
	l.each(cb: <this, anon_1>)
}
...
each(cb : '<any,(:lamba_1)>) {
	cb._2(lambda_1(parent: cb._1, item: item))
}
...
lambda_1(parent : 'any, item : 'class)
...
anon_1(this : 'lambda_1) {
	parent : this.parent as func
	this.item.x = this.item.x + parent.x
}
```


```
func() {
	counter : 5
	result : ^(item : 'class) { 
		item.x = item.x + counter
	}
	l.each(result)
}
```
```
func() {
	
}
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
* fix throw

# Future
* inline functions
* map
* stream
* weak pointer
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