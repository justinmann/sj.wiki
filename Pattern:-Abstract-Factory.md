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