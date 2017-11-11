In SJ, the abstract factory pattern can be implemented using interfaces, as in the below example. This is best solution if you require the ability to switch between implementations at run-time.
```
#button(
	click()'void
)

#buttonFactory(
	create()'#button
)

linuxButton#button(
	click() {
		// Handle click
		void
	}
)

linuxButtonFactory#buttonFactory(
	create() {
		linuxButton() as button
	}
)
```

### Not working yet
However, if you know which implementation is required at compile time, then you use compiler pre-processing to change the implementation which removes the interfaces and enables faster execution time, because interface methods cannot be inlined.
```
% os == "linux" {
button(
	click() {
		// Handle click
	}
)

buttonFactory(
	create() {
		button()
	}
)		
}%
```