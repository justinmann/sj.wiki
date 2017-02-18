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
	
	ibutton() {
		b as ibutton
	}
) { this }

b : newbutton()
ib : b as ibutton
ib.click()
```