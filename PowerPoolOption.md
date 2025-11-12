## 属性
**线程池可支持的最大线程数.**
```csharp
int MaxThreads;
```
**线程池中销毁线程的选项.**
```csharp
DestroyThreadOption DestroyThreadOption;
```
**线程池中的所有任务被允许运行的总最大时间, 在此时间后它们将被终止.**
```csharp
TimeoutOption TimeoutOption;
```
**线程池中单个任务被允许运行的默认最大时间, 在此时间后它将被终止.**
```csharp
TimeoutOption DefaultWorkTimeoutOption;
```
**设置后, 当线程池处于运行状态时, 它将定期触发.**
```csharp
RunningTimerOption RunningTimerOption;
```
**任务执行完毕后调用的默认回调函数.**
```csharp
Action<ExecuteResult<object>> DefaultCallback;
```
**指示线程池是否应以挂起状态启动.**
```csharp
bool StartSuspended;
```
**先进先出 (FIFO) 或 后进先出 (LIFO) 或 双端队列 (Deque).**
```csharp
QueueType QueueType;
```
**决定线程池启动时是否清除结果存储.**
```csharp
bool ClearResultStorageWhenPoolStart;
```
**决定线程池启动时是否清除失败任务的记录.**
```csharp
bool ClearFailedWorkRecordWhenPoolStart;
```
**创建类型为 `IStealablePriorityCollection<T>` 的 `WorkItemBase` 泛型实例的工厂函数.**
```csharp
Func<IStealablePriorityCollection<WorkItemBase>> CustomQueueFactory;
```
**任务ID的类型.**
```csharp
WorkIDType WorkIDType;
```
**拒绝策略.**
```csharp
RejectOption RejectOption;
```
**如果为true, 线程池一次只会窃取一个工作.**
```csharp
bool StealOneWorkOnly;
```
**表示是否启用指标的收集, 包括计数和持续时间.**
```csharp
bool EnableStatisticsCollection;
```
**控制线程池是否强制执行双端队列的所有权规则 (只有所有者可以在底部进行操作, 其他线程从顶部窃取).**
```csharp
bool EnforceDequeOwnership;
```

## 枚举
```csharp
enum QueueType { FIFO, LIFO, Deque };
enum WorkIDType { LongIncrement, Guid };
```