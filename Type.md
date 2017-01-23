Here are all intrinsic types
* int - always 64-bit signed
* float - always 64-bit
* char - always 8-bit
* bool
* array<t> - an array of fixed size where every element is the same type
* struct - when a function returns this, it is returning a struct

They are some more types that commonly used, but actually built using the above types
* list!t
* map![k, v]

String is implemented using list!char
```
"hello"
// Is the same as
['h', 'e', 'l', 'l', 'o']
```
