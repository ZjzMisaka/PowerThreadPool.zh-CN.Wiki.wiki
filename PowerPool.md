## 属性
**PowerPoolOption**
```csharp
PowerPoolOption PowerPoolOption;
```
**指示是否执行池空闲检查**
```csharp
bool EnablePoolIdleCheck;
```
[只读]  
**线程池是否正在运行**
```csharp
bool PoolRunning;
```
[只读]  
**线程池是否正在停止 (当用户调用 Stop(...) 时) .**  
**当线程池空闲时, `PoolStopping` 变为 `false`.**
```csharp
bool PoolStopping;
```
[只读]  
**空闲worker数**
```csharp
int IdleWorkerCount;
```
[只读]  
**等待中的任务数量**
```csharp
int WaitingWorkCount;
```
[只读]  
**等待中的任务 ID 列表**
```csharp
IEnumerable<WorkID> WaitingWorkList;
```
[只读]  
**失败的任务数量**  
当线程池重新启动时, 该值将重置为零
```csharp
int FailedWorkCount;
```
[只读]  
**失败的任务 ID 列表**  
当线程池重新启动时, 该列表将被清空
```csharp
IEnumerable<WorkID> FailedWorkList;
```
[只读]  
**正在运行的worker数**
```csharp
int RunningWorkerCount;
```
[只读]  
**存活的worker数**
```csharp
int AliveWorkerCount;
```
[只读]  
**长时间运行的worker数**
```csharp
int LongRunningWorkerCount;
```
[只读]  
**队列中的总等待时间 (毫秒) .**  
当线程池重新启动时, 将重置该值. 
```csharp
long TotalQueueTime;
```
[只读]  
**执行的总时间 (毫秒) .**  
当线程池重新启动时, 将重置该值. 
```csharp
long TotalExecuteTime;
```
[只读]  
**平均队列等待时间 (毫秒) .**  
当线程池重新启动时, 将重置该值. 
```csharp
long AverageQueueTime;
```
[只读]  
**平均执行时间 (毫秒) .**  
当线程池重新启动时, 将重置该值. 
```csharp
long AverageExecuteTime;
```
[只读]  
**从进入队列到完成的平均总时间 (毫秒) .**  
当线程池重新启动时, 将重置该值. 
```csharp
long AverageElapsedTime;
```
[只读]  
**从进入队列到完成的总时间 (毫秒) .**  
当线程池重新启动时, 将重置该值. 
```csharp
long TotalElapsedTime;
```
[只读]  
**线程池的运行时长.**  
当线程池重新启动时, 将重置该值.   
```csharp
TimeSpan RuntimeDuration;
```
## 事件
```csharp
event EventHandler<EventArgs> PoolStarted;
```
```csharp
event EventHandler<PoolIdledEventArgs> PoolIdled;
```
```csharp
event EventHandler<RunningWorkerCountChangedEventArgs> RunningWorkerCountChanged;
```
```csharp
event EventHandler<WorkStartedEventArgs> WorkStarted;
```
```csharp
event EventHandler<WorkEndedEventArgs> WorkEnded;
```
```csharp
event EventHandler<EventArgs>PoolTimedOut;
```
```csharp
event EventHandler<WorkTimedOutEventArgs>WorkTimedOut;
```
```csharp
event EventHandler<WorkStoppedEventArgs> WorkStopped;
```
```csharp
event EventHandler<WorkCanceledEventArgs> WorkCanceled;
```
```csharp
event EventHandler<ErrorOccurredEventArgs> ErrorOccurred;
```
## 函数
**阅读 [API总览](API-Summary).**

QueueWorkItem的重载非常之多, 但这是.net惯用的做法.  
我希望保持API的强类型, 但也不想引入源生成器, 因此使用空间换取使用便利.  
考虑到: 
- [Tuple](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Private.CoreLib/src/System/Tuple.cs)
- [Action](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Private.CoreLib/src/System/Action.cs)
- [Function](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Private.CoreLib/src/System/Function.cs)

都使用了类似的暴力重载方式, 我认为这是无可奈何的.  

### QueueWorkItem (同步任务)
```csharp
WorkID QueueWorkItem<T1>(Action<T1> action, T1 param1, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1>(Action<T1> action, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2>(Action<T1, T2> action, T1 param1, T2 param2, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2>(Action<T1, T2> action, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3> action, T1 param1, T2 param2, T3 param3, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3> action, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4> action, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4> action, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem(Action action, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Action action, WorkOption option);
WorkID QueueWorkItem(Action<object[]> action, object[] param, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Action<object[]> action, object[] param, WorkOption option);
WorkID QueueWorkItem<T1, TResult>(Func<T1, TResult> function, T1 param1, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, TResult>(Func<T1, TResult> function, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, TResult> function, T1 param1, T2 param2, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, TResult> function, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, TResult> function, T1 param1, T2 param2, T3 param3, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, TResult> function, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<TResult> function, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<TResult> function, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, WorkOption option);
WorkID QueueWorkItem<T1>(Action<T1, CancellationToken> action, T1 param1, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1>(Action<T1, CancellationToken> action, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2>(Action<T1, T2, CancellationToken> action, T1 param1, T2 param2, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2>(Action<T1, T2, CancellationToken> action, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3, CancellationToken> action, T1 param1, T2 param2, T3 param3, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3, CancellationToken> action, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4, CancellationToken> action, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4, CancellationToken> action, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5, CancellationToken> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5, CancellationToken> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem(Action<CancellationToken> action, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Action<CancellationToken> action, WorkOption option);
WorkID QueueWorkItem(Action<object[], CancellationToken> action, object[] param, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Action<object[], CancellationToken> action, object[] param, WorkOption option);
WorkID QueueWorkItem<T1, TResult>(Func<T1, CancellationToken, TResult> function, T1 param1, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, TResult>(Func<T1, CancellationToken, TResult> function, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, CancellationToken, TResult> function, T1 param1, T2 param2, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, CancellationToken, TResult> function, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, CancellationToken, TResult> function, T1 param1, T2 param2, T3 param3, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, CancellationToken, TResult> function, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, CancellationToken, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, CancellationToken, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, CancellationToken, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, CancellationToken, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<CancellationToken, TResult> function, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<CancellationToken, TResult> function, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<object[], CancellationToken, TResult> function, object[] param, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<object[], CancellationToken, TResult> function, object[] param, WorkOption option);
```
### QueueWorkItem (异步任务)
```csharp
WorkID QueueWorkItem(Func<Task> asyncFunc, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Func<Task> asyncFunc, WorkOption option);
WorkID QueueWorkItem(Func<object[], Task> asyncFunc, object[] param, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Func<object[], Task> asyncFunc, object[] param, WorkOption option);
WorkID QueueWorkItem<T1>(Func<T1, Task> asyncFunc, T1 param1, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1>(Func<T1, Task> asyncFunc, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2>(Func<T1, T2, Task> asyncFunc, T1 param1, T2 param2, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2>(Func<T1, T2, Task> asyncFunc, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3>(Func<T1, T2, T3, Task> asyncFunc, T1 param1, T2 param2, T3 param3, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3>(Func<T1, T2, T3, Task> asyncFunc, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4>(Func<T1, T2, T3, T4, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4>(Func<T1, T2, T3, T4, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Func<T1, T2, T3, T4, T5, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Func<T1, T2, T3, T4, T5, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<Task<TResult>> asyncFunc, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<Task<TResult>> asyncFunc, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<object[], Task<TResult>> asyncFunc, object[] param, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<object[], Task<TResult>> asyncFunc, object[] param, WorkOption option);
WorkID QueueWorkItem<T1, TResult>(Func<T1, Task<TResult>> asyncFunc, T1 param1, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, TResult>(Func<T1, Task<TResult>> asyncFunc, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, Task<TResult>> asyncFunc, T1 param1, T2 param2, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, Task<TResult>> asyncFunc, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem(Func<Task> asyncFunc, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Func<Task> asyncFunc, out Task task, WorkOption option);
WorkID QueueWorkItem(Func<object[], Task> asyncFunc, object[] param, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Func<object[], Task> asyncFunc, object[] param, out Task task, WorkOption option);
WorkID QueueWorkItem<T1>(Func<T1, Task> asyncFunc, T1 param1, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1>(Func<T1, Task> asyncFunc, T1 param1, out Task task, WorkOption option);
WorkID QueueWorkItem<T1, T2>(Func<T1, T2, Task> asyncFunc, T1 param1, T2 param2, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2>(Func<T1, T2, Task> asyncFunc, T1 param1, T2 param2, out Task task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3>(Func<T1, T2, T3, Task> asyncFunc, T1 param1, T2 param2, T3 param3, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3>(Func<T1, T2, T3, Task> asyncFunc, T1 param1, T2 param2, T3 param3, out Task task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4>(Func<T1, T2, T3, T4, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4>(Func<T1, T2, T3, T4, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, out Task task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Func<T1, T2, T3, T4, T5, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Func<T1, T2, T3, T4, T5, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, out Task task, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<object[], Task<TResult>> asyncFunc, object[] param, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<object[], Task<TResult>> asyncFunc, object[] param, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, TResult>(Func<T1, Task<TResult>> asyncFunc, T1 param1, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, TResult>(Func<T1, Task<TResult>> asyncFunc, T1 param1, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, Task<TResult>> asyncFunc, T1 param1, T2 param2, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, Task<TResult>> asyncFunc, T1 param1, T2 param2, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem(Func<CancellationToken, Task> asyncFunc, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Func<CancellationToken, Task> asyncFunc, WorkOption option);
WorkID QueueWorkItem(Func<object[], CancellationToken, Task> asyncFunc, object[] param, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Func<object[], CancellationToken, Task> asyncFunc, object[] param, WorkOption option);
WorkID QueueWorkItem<T1>(Func<T1, CancellationToken, Task> asyncFunc, T1 param1, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1>(Func<T1, CancellationToken, Task> asyncFunc, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2>(Func<T1, T2, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2>(Func<T1, T2, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3>(Func<T1, T2, T3, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3>(Func<T1, T2, T3, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4>(Func<T1, T2, T3, T4, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4>(Func<T1, T2, T3, T4, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Func<T1, T2, T3, T4, T5, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Func<T1, T2, T3, T4, T5, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<CancellationToken, Task<TResult>> asyncFunc, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<CancellationToken, Task<TResult>> asyncFunc, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<object[], CancellationToken, Task<TResult>> asyncFunc, object[] param, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<object[], CancellationToken, Task<TResult>> asyncFunc, object[] param, WorkOption option);
WorkID QueueWorkItem<T1, TResult>(Func<T1, CancellationToken, Task<TResult>> asyncFunc, T1 param1, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, TResult>(Func<T1, CancellationToken, Task<TResult>> asyncFunc, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem(Func<CancellationToken, Task> asyncFunc, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Func<CancellationToken, Task> asyncFunc, out Task task, WorkOption option);
WorkID QueueWorkItem(Func<object[], CancellationToken, Task> asyncFunc, object[] param, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem(Func<object[], CancellationToken, Task> asyncFunc, object[] param, out Task task, WorkOption option);
WorkID QueueWorkItem<T1>(Func<T1, CancellationToken, Task> asyncFunc, T1 param1, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1>(Func<T1, CancellationToken, Task> asyncFunc, T1 param1, out Task task, WorkOption option);
WorkID QueueWorkItem<T1, T2>(Func<T1, T2, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2>(Func<T1, T2, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, out Task task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3>(Func<T1, T2, T3, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3>(Func<T1, T2, T3, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, out Task task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4>(Func<T1, T2, T3, T4, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4>(Func<T1, T2, T3, T4, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, out Task task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Func<T1, T2, T3, T4, T5, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, out Task task, Action<ExecuteResultBase> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Func<T1, T2, T3, T4, T5, CancellationToken, Task> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, out Task task, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<CancellationToken, Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<CancellationToken, Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<object[], CancellationToken, Task<TResult>> asyncFunc, object[] param, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<object[], CancellationToken, Task<TResult>> asyncFunc, object[] param, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, TResult>(Func<T1, CancellationToken, Task<TResult>> asyncFunc, T1 param1, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, TResult>(Func<T1, CancellationToken, Task<TResult>> asyncFunc, T1 param1, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, out Task<ExecuteResult<TResult>> task, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, CancellationToken, Task<TResult>> asyncFunc, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, out Task<ExecuteResult<TResult>> task, WorkOption option);
```
### 控制
```csharp
void PauseIfRequested();
void StopIfRequested(Func<bool> beforeStop = null);
bool CheckIfRequestedStop();
void Wait(bool helpWhileWaiting = false);
void Wait(CancellationToken cancellationToken, bool helpWhileWaiting = false);
bool Wait(WorkID id, bool helpWhileWaiting = false);
bool Wait(WorkID id, CancellationToken cancellationToken, bool helpWhileWaiting = false);
List<WorkID> Wait(IEnumerable<WorkID> idList, bool helpWhileWaiting = false);
List<WorkID> Wait(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool helpWhileWaiting = false);
async Task WaitAsync();
async Task WaitAsync(CancellationToken cancellationToken);
async Task<bool> WaitAsync(WorkID id);
async Task<bool> WaitAsync(WorkID id, CancellationToken cancellationToken);
async Task<List<WorkID>> WaitAsync(IEnumerable<WorkID> idList);
async Task<List<WorkID>> WaitAsync(IEnumerable<WorkID> idList, CancellationToken cancellationToken);
ExecuteResult<TResult> Fetch<TResult>(WorkID id, bool removeAfterFetch = false, bool helpWhileWaiting = false);
ExecuteResult<TResult> Fetch<TResult>(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false);
ExecuteResult<object> Fetch(WorkID id, bool removeAfterFetch = false, bool helpWhileWaiting = false);
ExecuteResult<object> Fetch(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<TResult>> Fetch<TResult>(IEnumerable<WorkID> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<TResult>> Fetch<TResult>(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<object>> Fetch(IEnumerable<WorkID> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<object>> Fetch(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<TResult>> Fetch<TResult>(Func<ExecuteResult<TResult>, bool> predicate, bool removeAfterFetch = false, bool helpWhileWaiting = false);
async Task<ExecuteResult<TResult>> FetchAsync<TResult>(WorkID id, bool removeAfterFetch = false);
async Task<ExecuteResult<TResult>> FetchAsync<TResult>(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false);
async Task<ExecuteResult<object>> FetchAsync(WorkID id, bool removeAfterFetch = false);
async Task<ExecuteResult<object>> FetchAsync(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false);
async Task<List<ExecuteResult<TResult>>> FetchAsync<TResult>(IEnumerable<WorkID> idList, bool removeAfterFetch = false);
async Task<List<ExecuteResult<TResult>>> FetchAsync<TResult>(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false);
async Task<List<ExecuteResult<object>>> FetchAsync(IEnumerable<WorkID> idList, bool removeAfterFetch = false);
async Task<List<ExecuteResult<object>>> FetchAsync(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false);
bool Stop();
bool ForceStop();
bool Stop(WorkID id);
bool ForceStop(WorkID id);
List<WorkID> Stop(IEnumerable<WorkID> idList);
List<WorkID> ForceStop(IEnumerable<WorkID> idList);
void Pause();
bool Pause(WorkID id);
List<WorkID> Pause(IEnumerable<WorkID> idList);
void Resume(bool resumeWorkPausedByID = false);
bool Resume(WorkIDid);
List<WorkID> Resume(IEnumerable<WorkID> idList);
void Cancel();
bool Cancel(WorkIDid);
List<WorkID> Cancel(IEnumerable<WorkID> idList);
```
### 组
```csharp
Group GetGroup(string groupName);
ConcurrentSet<WorkID> GetGroupMemberSet(string groupName);
bool AddWorkToGroup(string groupName, WorkID workID);
bool RemoveWorkFromGroup(string groupName, WorkID workID);
void SetGroupRelation(string parentGroup, string childGroup);
bool RemoveGroupRelation(string parentGroup, string childGroup = null);
void ResetGroupRelation();
```
### 并行执行
```csharp
Group For(int start, int end, Action<int> body, int step = 1, string groupName = null);
Group For(int start, int end, Func<int, Task> body, int step = 1, string groupName = null)
Group For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null);
Group For<TSource>(int start, int end, IList<TSource> source, Func<TSource, Task> body, int step = 1, string groupName = null)
Group For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null);
Group For<TSource>(int start, int end, IList<TSource> source, Func<TSource, int, Task> body, int step = 1, string groupName = null)
Group ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null);
Group ForEach<TSource>(IEnumerable<TSource> source, Func<TSource, Task> body, string groupName = null)
Group ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null);
Group ForEach<TSource>(IEnumerable<TSource> source, Func<TSource, int, Task> body, string groupName = null)
Group Watch<TSource>(ConcurrentObservableCollection<TSource> source, Action<TSource> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)
Group Watch<TSource>(ConcurrentObservableCollection<TSource> source, Func<TSource, Task> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)
```
### 其他
```csharp
void Start();
void ClearResultStorage();
void ClearResultStorage(WorkID workID);
void ClearResultStorage(IEnumerable<WorkID> workIDList);
void ClearFailedWorkRecord();
void Dispose();
```