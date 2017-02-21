* interface
	* template return type
	* template arg
	* template interface
	* ref counting
	* return type release
	* return type heap
	* arg type release
	* arg type heap
	* verify function implements interface method type

* lambda
```
result'(item:class)void = {
	ghgk
}

result = ^(
	parent: this
	invoke(item: 'class) { }
) { this }
```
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
	l.each(cb: lambda_1(this, anon_1))
}
...
each(cb : '(parent: any, (:lamba_1)>) {
	cb._2(lambda_1(parent: cb._1, item: item))
}
...
lambda_1(parent : 'any, item : 'class) { this }
...
anon_1(this : 'lambda_1) {
	parent : this.parent as func
	this.item.x = this.item.x + parent.x
}
```
```
func() {
	counter : 5
	result'(:class)void : { 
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


# Future
* cast from interface to another interface
* interface derivation
* interface property - wrap field with function
* inline functions
* map
* stream
* weak pointer
* private var

* fix throw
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
