允许使用多个线程高效地并行执行循环. 此功能支持索引循环 (`For`), 以及基于集合的循环 (`ForEach`).

## For
`For` 设计用于并行执行循环, 在指定的索引范围内迭代. 它可以处理不同类型的集合, 且有各种灵活的重载.  

### 重载
1. `For(int start, int end, Action<int> body, int step = 1, string groupName = null)`  
    `For(int start, int end, Func<int, Task> body, int step = 1, string groupName = null)`  
    执行从`start`到`end`的循环, 并对每个索引执行指定的操作.  
    ```csharp
    // Do something before loop
    powerPool.For(0, 10, (i) => DoSomething(i)).Wait();
    powerPool.For(0, 10, async (i) => await DoSomething(i)).Wait();
    // Do something after loop
    ```
2. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null)`  
    `For<TSource>(int start, int end, IList<TSource> source, Func<TSource, Task> body, int step = 1, string groupName = null)`  
    在集合上执行从`start`到`end`的循环, 对每个元素执行指定的操作.  
    ```csharp
    // Do something before loop
    powerPool.For(0, 10, list, (item) => DoSomething(item)).Wait();
    powerPool.For(0, 10, list, async (item) => await DoSomething(item)).Wait();
    // Do something after loop
    ```
3. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null)`  
    `For<TSource>(int start, int end, IList<TSource> source, Func<TSource, int, Task> body, int step = 1, string groupName = null)`  
    在集合上执行从`start`到`end`的循环，对每个元素及其索引执行指定的操作.  
    ```csharp
    // Do something before loop
    powerPool.For(0, 10, list, (item, i) => DoSomething(item, i)).Wait();
    powerPool.For(0, 10, list, async(item, i) => await DoSomething(item, i)).Wait();
    // Do something after loop
    ```

### 参数
- `start`: 循环的起始索引.
- `end`: 循环的结束索引.
- `source`: 循环中要处理的元素的源集合.
- `body`: 每次循环迭代中执行的操作, 接收来自源集合的元素和迭代索引.  
- `step` (可选): 每个循环迭代的步长值. 默认为1.
- `groupName` (可选): 任务组的可选名称. 默认为null.

### 返回值
- [任务组对象](Work-Group#group-control)

## ForEach
`ForEach` 被设计用于并行迭代集合, 对每个元素应用指定的操作. 它适用于循环需要同时处理集合元素的场景.  

### 重载
1. `ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null)`  
    `ForEach<TSource>(IEnumerable<TSource> source, Func<TSource, Task> body, string groupName = null)`  
    在集合上执行一个循环, 对每个元素执行指定的操作.  
    ```csharp
    // Do something before loop
    powerPool.ForEach(list, (item) => DoSomething(item)).Wait();
    powerPool.ForEach(list, async (item) => await DoSomething(item)).Wait();
    // Do something after loop
    ```
2. `ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null)`  
    `ForEach<TSource>(IEnumerable<TSource> source, Func<TSource, int, Task> body, string groupName = null)`  
    在集合上执行一个循环, 对每个元素及其索引执行指定的操作.  
    ```csharp
    // Do something before loop
    powerPool.ForEach(list, (item, i) => DoSomething(item, i)).Wait();
    powerPool.ForEach(list, async (item, i) => await DoSomething(item, i)).Wait();
    // Do something after loop
    ```

### 参数
- `source`: 循环中要处理的元素的源集合.
- `body`: 要对源集合中的每个元素及其索引执行的操作.
- `groupName` (可选): 任务组的可选名称. 默认为null.

### Returns
- [任务组对象](Work-Group#group-control)