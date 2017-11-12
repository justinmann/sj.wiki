```
#control (
	layout(x: 'i32, y: 'i32)'void
)

#button (
	click()'void
)

button #button #control (
	click() {
		print("clicked")
		void
	}
) { this }

b : button()
ib : b as #button
ib.click()
```

A class does not need to actually implement an interface directly, it can create another class and use it to handle the interface implementation. Doing this requires overriding the default interace querying functionality:
```
#array!item (
	get(index : 'i32)'item
)

newbutton #button #array!control (
	b : button()
	children : array!control()

	as#button() {
		button as #button
	}

	as#array!control() {
		children as #array!control
	}	
) { this }

b : newbutton()
ib : b as #button
ib.click()
ia : ib as #array!control
```