除非你使用另一种函数式编程语言，比如ML或者Haskell，否则，你可能对不完全调用函数调用和柯里化函数并不熟悉。但是一旦你理解了这些概念，你就可以在自己的代码中使用它们了。

注：这篇文章之前发布在MSDN上，但是已经被大幅重写了。这个最新版本更加准确。

函数
如果你是新手，即使你已经明白了js方法如何返回方法，并且也了解了传递方法作为函数参数，我还是建议你阅读第一章节。如果你已经掌握了这些知识，那可以跳过这个章节直接去阅读不完全函数调用章节
现在让我们潜下心来看个非常简单的例子：
`function add(a, b) {
    return a + b;
  }

  add(1, 2);    // 3
  add(1, 3);    // 4
  add(1, 10);   // 11
  add(1, 9000); // 9001`
这个例子很简单，设想一下，你必须重复的调用一个函数，传递的第一个参数又是一样的。因为不必要的重复传递是导致错误的主要因素，所以一个方法就是你把重复的常量提取出来放到一个变量中，然后再在进行调用。
  
  `function add(a, b) {`
    `return a + b;`
  `}`

  `var value = 1;`

  `add(value, 2);    // 3`
  `add(value, 3);    // 4`
  `add(value, 10);   // 11`
  `add(value, 9000); // 9001`

As you can see, using a variable as an argument substitute definitely makes this code more easily updatable, which makes it more maintainable. On the other hand, this code is still unnecessarily repetitive. If adding the same value is going to be done many times, it might be helpful for us to create a more specialized function that has this behavior built-in.