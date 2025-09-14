# [PowerThreadPool](https://github.com/ZjzMisaka/PowerThreadPool)
![icon](https://github.com/ZjzMisaka/PowerThreadPool/assets/16731853/ee9956be-53b3-404f-aaf6-88c28bd833b3)

![Nuget](https://img.shields.io/nuget/v/PowerThreadPool?style=for-the-badge)
![Nuget](https://img.shields.io/nuget/dt/PowerThreadPool?style=for-the-badge)
![GitHub release (with filter)](https://img.shields.io/github/v/release/ZjzMisaka/PowerThreadPool?style=for-the-badge)
![GitHub Repo stars](https://img.shields.io/github/stars/ZjzMisaka/PowerThreadPool?style=for-the-badge)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/ZjzMisaka/PowerThreadPool/test.yml?style=for-the-badge)
[![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool?style=for-the-badge)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)
[![CodeFactor](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool/badge?style=for-the-badge)](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool)

PTP是一个功能全面且高性能的低争用线程池, 它支持细粒度的任务控制, 拥有灵活的并发和强大的错误处理能力, 能够轻松管理各种同步与异步工作负载.  

## 打包
```ps1
powershell -File build.ps1 -Version {Version}
```

## 安装
如果你想在你的项目中使用PowerThreadPool, 你可以 [直接从Nuget安装](https://www.nuget.org/packages/PowerThreadPool/).  
支持: Net40+ | Net5.0+ | netstandard2.0+  

## 入门
### 开箱即用: 执行一个简单的任务
PowerThreadPool的设计是开箱即用的. 对于简单的工作无需任何复杂的配置即可上手.  
```csharp
PowerPool powerPool = new PowerPool();
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
});
// Async
powerPool.QueueWorkItemAsync(async () =>
{
    // Do something
    // await ...;
});
```

### 使用回调
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* Some options */ });
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
    return result;
}, (res) => 
{
    // Callback of the work
});
// Async
powerPool.QueueWorkItemAsync(async () =>
{
    // Do something
    // await ...;
}, (res) =>
{
    // Callback of the work
});
```

### 使用配置选项
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* Some options */ });
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
    return result;
}, new WorkOption()
{
    // Some options
});
// Async
powerPool.QueueWorkItemAsync(async () =>
{
    // Do something
    // await ...;
}, new WorkOption()
{
    // Some options
});
```

### 参考
``` csharp
string QueueWorkItem<T1, ...>(Action<T1, ...> action, T1 param1, ..., *);
string QueueWorkItem(Action action, *);
string QueueWorkItem(Action<object[]> action, object[] param, *);
string QueueWorkItem<T1, ..., TResult>(Func<T1, ..., TResult> function, T1 param1, ..., *);
string QueueWorkItem<TResult>(Func<TResult> function, *);
string QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, *);
string QueueWorkItemAsync(Func<Task> asyncFunc, *);
string QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, *);
string QueueWorkItemAsync(Func<Task> asyncFunc, out Task task, *);
string QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, *);
```
- 星号 (*) 表示可选参数，可以是WorkOption或委托 (`Action<ExecuteResult<object>>` or `Action<ExecuteResult<TResult>>`), 取决于第一个参数是Action还是Func. 
- 在省略号 (…) 处, 最多可以提供五个泛型参数. 

## 更多
[测试与性能分析](Testing-And-Performance-Analysis) | [特性比较](Feature-Comparison)  
**参与**: [加入我们成长中的社区](https://github.com/ZjzMisaka/PowerThreadPool/discussions/258)  