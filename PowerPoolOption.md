## Properties
**The maximum number of threads that the thread pool can support.**
```csharp
int MaxThreads;
```
**The option for destroying threads in the thread pool.**
```csharp
DestroyThreadOption DestroyThreadOption;
```
**The total maximum amount of time that all works in the thread pool are permitted to run collectively before they are terminated.**
```csharp
TimeoutOption Timeout;
```
**The default maximum amount of time a work in the pool is allowed to run before it is terminated.**
```csharp
TimeoutOption DefaultWorkTimeout;
```
**After setting, it will be triggered regularly when the pool is in the running state.**
```csharp
RunningTimerOption RunningTimerOption;
```
**The default callback function that is called when a work finishes execution.**
```csharp
Action<ExecuteResult<object>> DefaultCallback;
```
**Indicates whether the pool should begin in a suspended state.**
```csharp
bool StartSuspended;
```
**FIFO or LIFO.**
```csharp
QueueType QueueType;
```
**Determines whether to clear the result storage when the pool starts.**
```csharp
bool ClearResultStorageWhenPoolStart;
```
**Determines whether to clear the records of failed work when the pool starts.**
```csharp
bool ClearFailedWorkRecordWhenPoolStart;
```
**A factory function that creates instances of `IStealablePriorityCollection<T>` of type `string`.**
```csharp
Func<IStealablePriorityCollection<string>> CustomQueueFactory;
```
## Enums
```csharp
enum QueueType { FIFO, LIFO };
```