[Todo List](https://github.com/justinmann/sj/wiki/Todo)

The SJ language based on the following principles:
* minimize heap allocation
* enforce thread locality for data - cross-thread communication via message queues
* cross platform & native code
* steal ideas from functional programming, but don't go too far

Let's say hello world with the simplest SJ program:
```
"hello"
```

# Why do you think the world needs another computer language?
Compiler design is an exercise in balancing tradeoffs. In an absolute sense there is no such thing as a perfect language they can only be judged relative to the problem being solved. This language is designed to be the fastest possible solution for single threaded logic. Every aspect of other languages that adds unnecessary CPU instructions is removed except if it will cause a major reduction in developer efficiency. For instance, class derivation is not supported and is replaced with object composition technique. There is no support for libraries, since that requires function linkage reducing the amount of function inlining possible. 
