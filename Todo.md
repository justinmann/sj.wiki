* interface
	* function type
	* interface definition list of function type
	* implements
	* cfuncdef with cintdef list
	* create cint from cintdef
	* ctype from interface
	* find interface type from name
	* create call to interface method
	* "cast" from function to interface
	* interface derivation
	* interface property - wrap field with function

```
interface ibutton(
	click: '(:int, :int) void 		// Can have default values
)

interface ibuttonfactory(
	create: '() ibutton
)

interface ilist(
)

buttonfactory: ^ implements ibuttonfactory(
	create() {
		button() as ibutton
	}
)

button implements ibutton, ilist (
	ibutton() { this as ibutton }	// Optional, will assume that interface is implemented by this class
	ilist() { children as ilist }	// Reqiured, this redirects the interface to point to an inner var 'children'

	click(x : 'int, y : 'int) { } // Cannot have default values
	children : list!node()
)

b : buttonfactory.create()
b.click(1, 1)

```


* lambda

result'(item:class)void = {
	ghgk
}

result = ^(
	parent: this
	invoke(item: 'class) { }
) { this }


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
