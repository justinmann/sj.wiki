To simplify storing minimally structured data, SJ supports tuple for storing and assigning data:
```
a : (1, "hello") // creates tuple2![i32, string]
a.item1 // gets first value in tuple -- 1
a.item2 // gets second value in tuple -- "hello"
(val:, name:) a // copies first value to val and second value to name

func() {

}
```