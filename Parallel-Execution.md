Allows for the efficient execution of loops in parallel using multiple threads. This functionality supports both indexed loops (`For`) and collection-based loops (`ForEach`), enabling improved performance through concurrent work execution.

## For
`For` designed to execute a loop in parallel, iterating over a specified range of indices. It can handle different types of collections and provides flexibility with various overloads.

### Overloads
1. `For(int start, int end, Action<int> body, int step = 1, string groupName = null)`  
    Executes a loop from `start` to `end` with the specified action to be performed on each index.  
    ```csharp
    // Do something before loop
    powerPool.For(0, 10, (i) => DoSomething(i)).Wait();
    // Do something after loop
    ```
2. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null)`  
    Executes a loop over a collection from `start` to `end`, performing the specified action on each element.
    ```csharp
    // Do something before loop
    powerPool.For(0, 10, list, (item) => DoSomething(item)).Wait();
    // Do something after loop
    ```
3. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null)`  
    Executes a loop over a collection from `start` to `end`, performing the specified action on each element and its index.
    ```csharp
    // Do something before loop
    powerPool.For(0, 10, list, (item, i) => DoSomething(item, i)).Wait();
    // Do something after loop
    ```

### Parameters
- `start`: The start index of the loop.
- `end`: The end index of the loop.
- `source`: The source collection of elements to be processed in the loop.
- `body`: The action to execute for each loop iteration, receiving an element from the source collection and the iteration index.
- `step` (optional): The step value for each loop iteration. Default is 1.
- `groupName` (optional): The optional name for the group. Default is null.

### Returns
- [Group object](Work-Group#group-control)

## ForEach
`ForEach` is designed to iterate over a collection in parallel, applying a specified action to each element. It is suitable for scenarios where the loop needs to process elements of a collection concurrently.

### Overloads
1. `ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null)`  
    Executes a loop over a collection, performing the specified action on each element.
    ```csharp
    // Do something before loop
    powerPool.ForEach(list, (item) => DoSomething(item)).Wait();
    // Do something after loop
    ```
2. `ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null)`  
    Executes a loop over a collection, performing the specified action on each element and its index.
    ```csharp
    // Do something before loop
    powerPool.ForEach(list, (item, i) => DoSomething(item, i)).Wait();
    // Do something after loop
    ```

### Parameters
- `source`: The source collection of elements to be processed.
- `body`: The action to execute for each element in the source collection and its index.
- `groupName` (optional): The optional name for the group. Default is null.

### Returns
- [Group object](Work-Group#group-control)