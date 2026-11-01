如果设置了 `WorkOption.Dependencies`, 直到所有依赖的任务执行完毕, 该任务都不会开始. 

```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption { ShouldStoreResult = true });

WorkID id0 = powerPool.QueueWorkItem(() =>
{
    // Do something
});
WorkID id1 = powerPool.QueueWorkItem(() =>
{
    // Do something
});

powerPool.QueueWorkItem(() =>
{
    // Do something
},
new WorkOption()
{
    Dependencies = new ConcurrentSet<WorkID>() { id0, id1 }
});
```

使用 `WorkOption.Dependencies` 需要将 `PowerPoolOption.ShouldStoreResult` 设为 `true`; 否则在提交任务时会抛出 `InvalidOperationException`, 因为没有存储的结果时, 前置任务已结束的依赖将永远无法解析.  
如果前置任务已以失败状态结束, 依赖它的任务将立即失败, 其结果会以 `WorkStatus.Failed` 存储.  

如果提交任务时检测到存在循环依赖, 则会抛出`CycleDetectedException`异常.  