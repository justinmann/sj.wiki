# Welcome to SJ!

Let's start with the obligatory Hello World app:
```
"hello world"
```

Let's get a little more advanced and jump into the classic game of high/low:
```
include "common/common.sj"

console.write("Shall we play\n")

num : random.nextInt() % 10 + 1
isCorrect = false

while !isCorrect {
    str : console.readLine()
    guess : parse.toInt(str)
    isCorrect = if guess < num {
                    console.write("Too Low\n")
                    false
                } else if guess > num {
                    console.write("Too high\n")
                    false
                } else {
                    true
                }
}

console.write("Correct\n")
```

If you come from a Java/C#/C/C++ background you will immediately recognize most of the syntax. You will notice a few interesting variations from the aforementioned languages:
* last statement in a block is used as the return value -- this is useful with if/else blocks
* two types of assignments ":" which is one-time or immutable and "=" which can change value -- immutable assignments make code faster


