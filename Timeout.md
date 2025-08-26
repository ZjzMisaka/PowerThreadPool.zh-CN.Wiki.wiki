**PowerPoolOption.TimeoutOption**：表示线程池中所有任务总共可以运行的最长时间, 超过该时间后它们将被终止. 它包括一个以毫秒 (ms) 为单位的持续时间和一个用于[强制停止任务](Work-Control#force-stop)的布尔标志. 

**PowerPoolOption.DefaultWorkTimeoutOption**：表示线程池中单个任务可以运行的默认最长时间, 超过该时间后任务将被终止. 它包括一个以毫秒 (ms) 为单位的持续时间和一个用于[强制停止任务](Work-Control#force-stop)的布尔标志. 

```csharp
PowerPool powerPool = new PowerPool();
powerPool.PowerPoolOption = new PowerPoolOption()
{
    TimeoutOption = new TimeoutOption() { Duration = 10000, ForceStop = false },
    DefaultWorkTimeoutOption = new TimeoutOption() { Duration = 3000, ForceStop = false },
};
```

**WorkOption.TimeoutOption**：表示某个特定任务可以运行的最长时间, 超过该时间后任务将被终止. 它包括一个以毫秒 (ms) 为单位的持续时间和一个用于[强制停止任务](Work-Control#force-stop)的布尔标志. 

```csharp
powerPool.QueueWorkItem(() => 
{
    // Do something
}, new WorkOption()
{
    TimeoutOption = new TimeoutOption() { Duration = 2000, ForceStop = true }
});
```