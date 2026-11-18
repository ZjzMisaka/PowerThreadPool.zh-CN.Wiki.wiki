# [PowerThreadPool](https://github.com/ZjzMisaka/PowerThreadPool)
![icon](https://github.com/ZjzMisaka/PowerThreadPool/assets/16731853/ee9956be-53b3-404f-aaf6-88c28bd833b3)

[![.NET Foundation Seed Project](https://img.shields.io/badge/.NET_Foundation-Seed_Project-512bd4?style=flat-square)](https://github.com/dotnet-foundation/projects/blob/main/readme.md#project-levels)

![Nuget](https://img.shields.io/nuget/v/PowerThreadPool?style=flat-square)
![Nuget](https://img.shields.io/nuget/dt/PowerThreadPool?style=flat-square)
![GitHub release (with filter)](https://img.shields.io/github/v/release/ZjzMisaka/PowerThreadPool?style=flat-square)
![GitHub Repo stars](https://img.shields.io/github/stars/ZjzMisaka/PowerThreadPool?style=flat-square)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/ZjzMisaka/PowerThreadPool/test.yml?style=flat-square)
[![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool?style=flat-square)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)
[![CodeFactor](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool/badge?style=flat-square)](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool)

一个全面且高效的低竞争线程池, 用于管理同步和异步工作负载. 它提供精细的工作控制, 灵活的并发性和健壮的错误处理.  

## 状态
该项目目前是.NET基金会的种子项目. 也即它是一个基金会​​的 "新兴" 项目, 旨在促进社区生态的发展. 

## 架构
<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Architecture" title="Architecture PlantUML Code">
    <img alt="image" src="https://github.com/user-attachments/assets/d7395bad-9c16-4a9b-b713-f5b7da25039d" />
</a>

## 为什么使用PTP
1. 提供丰富, 细致而易用的控制原语.  
2. Pool/Worker/Work具有明确的状态, 在生命周期内受到管理, 不会出现孤儿任务.  
3. 原生支持异步而非直接封装`Task.Run`, [使PTP高级特性被应用在续体上](Sync-Async#为什么这么做).  
4. 统一同步/异步特性的对外接口.  
5. 采用了CAS, 工作窃取和启发式防抖算法等优化手段以兼顾功能与性能.  

PTP适合有复杂同/异步任务控制与管理需求的场景, 例如批处理/数据处理流水线工具, 游戏引擎扩展工具, 依赖用户交互的桌面应用程序等.  
但是, 如果你的产品在性能非常低的设备上运行, 或者主要由瞬时 "即发即忘" 任务组成, 或者需要优化每一纳秒, 或者你和你的团队已经拥有舒适的工作流程和框架, 那么就没有引入的必要.  

## 安装
如果你想在项目中使用PowerThreadPool, 可以 [直接从Nuget安装](https://www.nuget.org/packages/PowerThreadPool/) PTP.  
支持: .NET Framework 4.0+ | .NET 5.0+ | .NET Standard 2.0+  

```bash
dotnet add package PowerThreadPool
```

## 入门
### 开箱即用: 执行一个简单的任务
PTP的设计是开箱即用的. 对于简单的任务无需任何复杂的配置即可上手.  
```csharp
PowerPool powerPool = new PowerPool();
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
});
// Async
powerPool.QueueWorkItem(async () =>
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
powerPool.QueueWorkItem(async () =>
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
powerPool.QueueWorkItem(async () =>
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
// Sync
WorkID QueueWorkItem<T1, ...>(Action<T1, ..., ?> action, T1 param1, ..., *);
WorkID QueueWorkItem(Action<?> action, *);
WorkID QueueWorkItem(Action<object[], ?> action, object[] param, *);
WorkID QueueWorkItem<T1, ..., TResult>(Func<T1, ..., ?, TResult> function, T1 param1, ..., *);
WorkID QueueWorkItem<TResult>(Func<?, TResult> function, *);
WorkID QueueWorkItem<TResult>(Func<object[], ?, TResult> function, object[] param, *);
// Async
WorkID QueueWorkItem<T1, ...>(Func<T1, ..., ?, Task> asyncFunc, T1 param1, ..., _, *);
WorkID QueueWorkItem(Func<?, Task> asyncFunc, _, *);
WorkID QueueWorkItem(Func<object[], ?, Task> asyncFunc, object[] param, _, *);
WorkID QueueWorkItem<T1, ..., TResult>(Func<T1, ..., ?, Task<TResult>> asyncFunc, T1 param1, ..., _, *);
WorkID QueueWorkItem<TResult>(Func<?, Task<TResult>> asyncFunc, _, *);
WorkID QueueWorkItem<TResult>(Func<object[], ?, Task<TResult>> asyncFunc, object[] param, _, *);
```

|通配符|说明|
|----|----|
|*|`WorkOption` \| `WorkOption<T>`: 用于自定义任务行为的选项. <br>`Action<ExecuteResult<T>>`: 在任务执行完成后执行的回调.|
|...|最多可以提供五个泛型参数.|
|_|一个`out`参数（`Task` \| `Task<ExecuteResult<TResult>>`）, 它返回一个异步执行的`Task`表示`asyncFunc`任务|
|?|一个`CancellationToken`. 当调用`Stop(...)`函数时, 通知会被正确传递到此`CancellationToken`.|

## 打包
```ps1
powershell -File build.ps1 -Version {Version}
```

## 更多
[测试与性能分析](Testing-And-Performance-Analysis) | [特性比较](Feature-Comparison) | [知识库](https://github.com/ZjzMisaka/PowerThreadPool/issues?q=is%3Aissue%20label%3A%22knowledge%20base%22)  
**参与**: [加入成长中的社区](https://github.com/ZjzMisaka/PowerThreadPool/discussions/258)  