```
interface ibutton (
	click: ()void
)

button implements ibutton (
	click() {
		print("clicked")
		void
	}
) { this }

b : button()
ib : b as ibutton
ib.click()
```

A class does not need to actually implement an interface directly, it can create another class and use it to handle the interface implementation. Doing this requires overriding the default interace querying functionality:
```
newbutton implements ibutton (
	b : button()
	
	as(i : 'interface) {
		if (i == ibutton) {
			b as ibutton
		} else {
			// this == "as" function, parent == "newbutton" function
			// invoking an interface like a function cannot be overridden using the "as" function
			i(parent)	
		}
	}
) { this }

b : newbutton()
ib : b as ibutton
ib.click()
```