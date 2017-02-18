```
@control (
	layout: (:int, :int) void
)

@button[@control] (
	click: () void
)

@list!item (
	get: (:int)item
)

button @button (
	click() {
		print("clicked")
		void
	}
) { this }

b : button()
ib : b as @button
ib.click()
```

A class does not need to actually implement an interface directly, it can create another class and use it to handle the interface implementation. Doing this requires overriding the default interace querying functionality:
```
newbutton@[button, list!@control] (
	b : button()
	children: list!@control

	@list!@control() {
		children as @list!@control
	}	
) { this }

b : newbutton()
ib : b as @button
ib.click()
```