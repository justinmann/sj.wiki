```
@control (
	layout: (:int, :int) void
)

@button < @control (
	click: () void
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
newbutton @button (
	b : button()
	
	@button() {
		b as @button
	}
) { this }

b : newbutton()
ib : b as @button
ib.click()
```