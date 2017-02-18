```
#control (
	layout: (:int, :int) void
)

#button #control (
	click: () void
)

button #button (
	click() {
		print("clicked")
		void
	}
) { this }

b : button()
ib : b#button
ib.click()
```

A class does not need to actually implement an interface directly, it can create another class and use it to handle the interface implementation. Doing this requires overriding the default interace querying functionality:
```
#list!item (
	get: (:int)item
)

newbutton #button, #list!#control (
	b : button()
	children: list!#control

	#list!#control() {
		children#list!#control
	}	
) { this }

b : newbutton()
ib : b#button
ib.click()
```