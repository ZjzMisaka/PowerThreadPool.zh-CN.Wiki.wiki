## 属性
**自定义的任务ID.如果设为null, 线程池将使用Guid作为任务ID.**
```csharp
string CustomWorkID;
```
**任务的组名.**
```csharp
string Group;
```
**任务允许运行的最长时间, 超过此时间将被终止.**
```csharp
TimeoutOption TimeoutOption;
```
**任务完成执行时调用的回调函数.**
```csharp
Action<ExecuteResult<TResult>> Callback;
```
**任务的优先级. 优先级较高的任务 (由较大的数值表示) 将优先执行.**
```csharp
int WorkPriority;
```
**指定 `System.Threading.Thread` 的调度优先级.**
```csharp
ThreadPriority ThreadPriority;
```
**获取/设置线程池中线程的后台运行状态.**
```csharp
bool IsBackground;
```
**此任务依赖的一组任务.在所有依赖的任务执行完成之前, 此任务不会开始.**
```csharp
ConcurrentSet<WorkID> Dependencies;
```
**是否为[长时间运行的任务](Thread-Pool-Sizing#thread-starvation).**
```csharp
bool LongRunning;
```
**如果执行失败, 是否重试该任务.**
```csharp
RetryOption RetryOption;
```
**是否存储任务结果.**
```csharp
bool ShouldStoreResult;
```
**是否应将任务放入本地Worker的队列中**
```csharp
WorkPlacementPolicy WorkPlacementPolicy;
```
**表示Post异步续体时是否自动检查任务是否停止.**
```csharp
bool AutoCheckStopOnAsyncTask;
```
**启用任务跟踪.**  
若为 true, 可通过 WorkID 对任务进行控制.  
```csharp
bool EnableWorkTracking;
```

## 枚举
```csharp
enum WorkPlacementPolicy { PreferLocalWorker, PreferIdleThenLocal, PreferIdleThenLeastLoaded };
```