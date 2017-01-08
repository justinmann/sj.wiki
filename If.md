The syntax is very C-like, but the `()` around the condition is not used and the [block](https://github.com/justinmann/sj/wiki/Block) must be surrounded by `{}`
```
if x == 0 {
	"hi"
} else {
	"bye"
}
```

The `if` statement will return a value, so if you want to choose between two possible values: hi and bye, based on x you could write it like this:
```
result : if x == 0 { "hi" } else { "bye" }
```

Or if you want to make a more complex decision with an `else if`:
```
result : if x == 0 { "hi" } else if x == 1 { "hello" } else { "bye" }
```

If the "else" block is not used then it will use the default value for the type in the "if" condition
```
x : 1
result : if x == 0 { true } // result will be false which is the default value for type bool
result : if x == 0 { 1 }    // result will be 0 which is the default value for type int
result : if x == 0 { 1.0 }  // result will be 0.0 which is the default value for type float
result : if x == 0 { "hi" } // result will be "" which is the default value for type string
```