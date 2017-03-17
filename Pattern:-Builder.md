The builder pattern is.

```
button(
	color :'color
	text :'string
) { this }

buttonBuilder(
	color = colors.red
	text = ""
	
	setColor(c'color) { 
		color = c
		this
	}
	
	setText(t'string) { 
		text = t
		this
	}
	
	build() {
		button(
			color: color,
			text: text
		)
	}
) { this }
```