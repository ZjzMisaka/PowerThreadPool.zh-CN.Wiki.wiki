PowerThreadPool原生支持同步与异步任务, 实现了同步-异步任务无缝混排, 对同步与异步任务的生命周期和结果有一致的控制方式与结果获取.  

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Sync-Async-PlantUML" title="Sync Async PlantUML">
<img alt="image" src="https://github.com/user-attachments/assets/37266939-7d9b-4378-8331-c34763ea18a6" />
</a>

### 同步任务
PowerThreadPool 允许通过[QueueWorkItem函数](PowerPool#queueworkitem-同步任务) 实现多种方式的同步任务提交, 包括无参/有参的 Action, Func, 支持泛型参数和返回值.  
```csharp
powerPool.QueueWorkItem(() =>
{
    Thread.Sleep(1000);
});
```

### 异步任务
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

异步任务的全部功能与同步任务完全一致. PowerThreadPool 对异步任务的一致管理不会牺牲异步的本质特性, 但它会让异步任务的调度和生命周期受到线程池的统一管理, 实现了 "统一入口, 统一控制" . 不过, 这种统一管理下, 异步任务的 "线程无关性" 依然保留, 不会变成同步阻塞执行, 也不会强行把异步任务塞进线程池线程执行主逻辑.  

对于不使用`ConfigureAwait(false)`的第三方库: 虽然我们无法改变它的代码逻辑, 但由于PTP默认会在续体之间插入中断判断, 在执行到await处时依旧响应`Stop(...)`.  
对于使用`ConfigureAwait(false)`的第三方库:  
- 若有控制需求: 你可以使用传入`CancellationToken`的重载并传递给第三方库. 当调用池范围的`Stop`, 或使用当前Work的id为参数调用`Stop`函数时, 通知都会被正确传递到此`CancellationToken`.  
- 若无控制需求: 可以放任不管, 因为PTP不直接管理其续体, 而第三方库本身也不会依赖于PTP的高级功能, 不需要受到管理.  

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Async-Swimlane-Diagram" title="Async Swimlane Diagram">
<img src="https://github.com/user-attachments/assets/f1ee50e1-555c-49f1-bb82-f57deaaeba13" />
</a>

### 混合执行
可以在 PowerThreadPool 中同时混合同步与异步任务, 统一管理. 例如: 
```csharp
powerPool.QueueWorkItem(() => {/*同步任务*/});
powerPool.QueueWorkItem(async () => {/*异步任务*/});
```
所有任务都可以通过一致的接口进行暂停, 恢复, 取消, 分组, 结果收集等操作. 
