PowerThreadPool原生支持同步与异步任务, 实现了同步-异步任务无缝混排, 对同步与异步任务的生命周期和结果有一致的控制方式与结果获取.  

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Sync-Async-PlantUML" title="Sync Async PlantUML">
<img alt="image" src="https://github.com/user-attachments/assets/37266939-7d9b-4378-8331-c34763ea18a6" />
</a>

## 同步任务
PowerThreadPool 允许通过[QueueWorkItem函数](PowerPool#queueworkitem-同步任务) 实现多种方式的同步任务提交, 包括无参/有参的 Action, Func, 支持泛型参数和返回值.  
```csharp
powerPool.QueueWorkItem(() =>
{
    Thread.Sleep(1000);
});
```

## 异步任务
PowerThreadPool 原生支持 `Task` 或 `Task<TResult>` 类型的异步任务, 可通过 [QueueWorkItem函数](PowerPool#queueworkitem-异步任务) 提交异步任务  
```csharp
powerPool.QueueWorkItem(async () =>
{
    await Task.Delay(1000);
});
```

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/PTP-Managed-Zone" title="PTP Managed Zone">
<img alt="image" src="https://github.com/user-attachments/assets/f4d9cf19-7a38-41bc-85ad-f92438943b41" />
</a>

PowerThreadPool 能够将异步任务像同步任务一样纳入线程池的统一管理体系, 包括调度, 等待, 分组, 结果收集, 取消, 暂停, 恢复与异常处理等等. 这极大地简化了 .NET 多线程和异步场景下的复杂性, 让开发者无需关注异步细节, 专注于业务逻辑.  

异步任务的功能与同步任务保持一致. PowerThreadPool 对异步任务的一致管理不会牺牲异步的本质特性, 但它会让异步任务的调度和生命周期受到线程池的统一管理, 实现了 "统一入口, 统一控制" .  
这种统一管理下, 异步任务的异步操作的线程独立性依然保留: 它们在等待未完成的操作期间仍然释放`Worker`, 不会被转换为长时间阻塞的工作线程执行.  

### 为什么这么做

PTP做的事情本质上是把异步续体也作为一个`Work`进行管理, 使其继续进入PTP的调度, 控制和统计体系. 这样任务可以享受到暂停, 停止等特性以及`WorkOption`配置在异步任务的每个受管理的续体上继续成立 (例如`WorkPriority`, `ThreadPriority`, `IsBackground`, `LongRunning` 等等).  

**例1. `WorkOption` 中的设置 (以WorkPriority为例):**  
使用PTP可以使任务整体受到优先级管理且正确编排.  
若使用`Task`封装的话, 通常只能在以下两种不理想策略之间选择:  
- "仅开始遵守优先级", 这是最常见的普通封装方式, 优先级只决定异步任务的启动顺序，不决定异步任务的延续执行顺序.  
- "只有优先的任务完成后才能执行次优先的任务, 期间即使优先任务在进行异步IO, 有空闲线程额度, 也无法穿插低优先的任务". 这会导致严重的资源浪费, 破坏`async`的并发价值. 

看基准测试: 我构建了一些简单常见的支持优先级编排的线程池实例, 并将其与PTP作比较, 传入一些不同优先级的任务, 并观察其总执行时间与高优先级任务的总执行时间.  
可以看到总执行时间相等, 但PTP的高优先级任务的总执行时间大约只有其他实现的二分之一乃至三分之一.  

**BenchmarkTotalExecutionTimeOfAllPriorityWork**  
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of these 600 tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 985.9 ms | 0.26 ms | 0.20 ms |  1.00 |   1.56 MB |        0.80 |
| TestPriorityPropagatedViaPerPriorityLane  | 989.4 ms | 0.51 ms | 0.40 ms |  1.00 |   1.69 MB |        0.87 |
| TestPriorityPropagatedViaSyncContext      | 985.5 ms | 1.23 ms | 1.02 ms |  1.00 |    1.6 MB |        0.82 |
| TestPowerThreadPool                       | 986.0 ms | 0.31 ms | 0.26 ms |  1.00 |   1.95 MB |        1.00 |

**BenchmarkTotalExecutionTimeOfHighPriorityWork**  
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of the 200 high priority tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|----------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 972.3 ms | 19.14 ms |  35.48 ms |  2.82 |    0.12 |   1.53 MB |        1.00 |
| TestPriorityPropagatedViaPerPriorityLane  | 673.8 ms | 51.57 ms | 152.06 ms |  1.96 |    0.44 |   1.54 MB |        1.01 |
| TestPriorityPropagatedViaSyncContext      | 682.8 ms | 38.38 ms | 110.75 ms |  1.98 |    0.32 |   1.57 MB |        1.02 |
| TestPowerThreadPool                       | 344.5 ms |  6.66 ms |   8.18 ms |  1.00 |    0.03 |   1.53 MB |        1.00 |

**例2. 控制原语:**  
`PauseIfRequestedAsync`, `StopIfRequested`这类需要当前`Worker`上下文的控制API, 通常要求在PTP Worker中调用.  
例如`PauseIfRequestedAsync`在无法取得当前`Worker`时会抛出`InvalidOperationException`.  
```csharp
// Directly get current thread worker since it is guaranteed to exist
// If not, just let Work execute failed
if (!GetCurrentThreadWorker(out worker))
{
    throw new InvalidOperationException("PauseIfRequested must be called on a PowerPool worker thread.");
}
```
通过续体管理, 用户可以在自己的异步任务中任何地方调用这些原语, 而不需要烦恼为什么 "明明在传入`QueueWorkItem`的函数内部调用了`PauseIfRequestedAsync`, 却抛出了`InvalidOperationException`异常" 

**例3. 执行时间统计:**  
异步任务被拆成多个在`Worker`上运行的片段后, PTP可以累加这些片段真正占用Worker的时间, 而不是把await外部I/O的等待时间也算入计时.  
这使得异步任务和同步任务都可以用统一的`ExecuteResult`/`WorkEndedEventArgs`查看执行统计, 同时保留async在等待I/O时不占用线程的特性.  

### 第三方代码

虽然第三方代码不依赖PTP的高级功能, 但不能否认, .NET生态的标准仍然是使用`CancellationToken`进行基本的控制管理, 也就是说调用第三方代码时传入`CancellationToken`是一个存在且必要的需求.  

对于不使用`ConfigureAwait(false)`的第三方库: 虽然我们无法改变它的代码逻辑, 但由于PTP默认会在续体之间插入中断判断, 在执行到await处时依旧响应`Stop(...)`. 当然, 也可使用传入`CancellationToken`的重载并将`CancellationToken`传递给第三方库, 使得控制范围更深入.  
对于使用`ConfigureAwait(false)`的第三方库:  
- 若有控制需求: 你可以使用传入`CancellationToken`的重载并将`CancellationToken`传递给第三方库. 当调用池范围的`Stop`, 或使用当前Work的id为参数调用`Stop`函数时, 通知都会被正确传递到此`CancellationToken`.  
- 若无控制需求: 可以放任不管, 因为PTP不直接管理其续体, 而第三方库本身也不会依赖于PTP的高级功能, 不需要受到管理.  

第三方库内部使用`ConfigureAwait(false)`只会影响第三方库内部续体是否经过PTP的上下文.   
无论第三方库内部是否使用`ConfigureAwait(false)`, 入口await之后的续体会重新回到 PTP Worker，因此用户仍可以在这些续体中正确使用PTP特性.  

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Async-Swimlane-Diagram" title="Async Swimlane Diagram">
<img src="https://github.com/user-attachments/assets/f1ee50e1-555c-49f1-bb82-f57deaaeba13" />
</a>

例外: 若用户代码自身调用`ConfigureAwait(false)`, 那么逃离控制是不可避免的. 在显式调用之前, 用户应该知晓其后果, 本文中其他部分也是如此.  

## 混合执行
可以在 PowerThreadPool 中同时混合同步与异步任务, 统一管理. 例如: 
```csharp
powerPool.QueueWorkItem(() => {/*同步任务*/});
powerPool.QueueWorkItem(async () => {/*异步任务*/});
```
所有任务都可以通过一致的接口进行暂停, 恢复, 取消, 分组, 结果收集等操作. 