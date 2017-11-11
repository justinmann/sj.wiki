```
#icontrol (
	layout(x: i32, y: i32)'void
)

#ibutton (
	click()'void
)

button #[ibutton, icontrol] (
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
#iarray!item (
	get(index : i32)'item
)

newbutton #[ibutton, iarray!control] (
	b : button()
	children : array!control()

	asIbutton() {
		button as ibutton
	}

	asIarray!control() {
		children as iarray!control
	}	
) { this }

b : newbutton()
ib : b as ibutton
ib.click()
```