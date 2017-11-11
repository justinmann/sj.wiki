The composite pattern is used to divide the task into many smaller classes, usually where each of those classes are derived from a common base class. In SJ, there is no support class derivation so we accomplish the same behavior using a base interface:
```
#node(
	draw()
	click()
	children :' list!#node
)

button # node(
	draw()
	click()
	children : list!#node()
)

table # node(
	draw()
	click()
	children : list!#node()
)
```