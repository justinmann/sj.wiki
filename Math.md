Adding by 1:
```
x ++
x += 1
x = x + 1
```

Subtracting by 1:
```
x --
x -= 1
x = x - 1
```

For floats you can only:
```
x = x + 1.0
```

Not operation:
```
!true  // this is false
!1 < 2 // this is false
!1     // compiler error: not can only be used on bool
```

Comparison:
```
1 < 2		// true
1.0 > 2.0	// false
1.0 < 2		// compiler error: left and right value must be the same type 
true < false	// compiler error: comparison is not support on bool
```