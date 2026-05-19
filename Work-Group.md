可以使用 [`WorkOption.Group`](WorkOption) 为任务设置一个组.   
```csharp
powerPool.QueueWorkItem(() =>
{
    // Do something
}, new WorkOption()
{
    Group = "GroupName"
});
```
这样, 通过已经设置的组可以批量控制任务的执行.   
```csharp
powerPool.GetGroup("GroupName").Wait();
powerPool.Wait(powerPool.GetGroupMemberSet("GroupName"));
```

### 组对象
`PowerPool.GetGroup(string groupName)` 将返回一个组对象, 该对象具有控制属于该组的任务的功能. 

### 属性
[只读]  
**组名**
```csharp
string Name;
```
[Get only]  
**获取由此组的当前成员的任务ID集合.**
```csharp
ConcurrentSet<WorkID> MemberSet;
```
[Get only]  
**获取成员的总数量.**
```csharp
int MemberCount;
```

### 组控制
组对象具有以下用于组控制的功能, 类似于 [线程池和任务控制](Work-Control).   

|名称|简介|返回值|
|---|---|---|
|Add(WorkID workID)|将任务添加到组. |如果任务不存在, 则返回 `false`. <br />修改 `WorkOption.Group`. |
|Remove(WorkID workID)|从组中移除任务. |如果任务不存在, 或者任务不属于该组, 则返回 `false`. |
|Wait(bool helpWhileWaiting = false)|等待直到该组中的所有任务完成. ||
|Wait(CancellationToken cancellationToken, bool helpWhileWaiting = false)|等待直到该组中的所有任务完成. ||
|WaitAsync(bool helpWhileWaiting = false)|异步等待直到该组中的所有任务完成. ||
|WaitAsync(CancellationToken cancellationToken, bool helpWhileWaiting = false)|异步等待直到该组中的所有任务完成. ||
|Fetch<TResult>(bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |返回任务结果列表. |
|Fetch<TResult>(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |返回任务结果列表. |
|Fetch(bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |返回任务结果列表. |
|Fetch(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |返回任务结果列表. |
|Fetch<TResult>(Func<ExecuteResult<TResult>, bool> predicate, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |返回任务结果列表. |
|FetchAsync<TResult>(bool removeAfterFetch = false, bool helpWhileWaiting = false)|异步获取任务结果. |返回任务结果列表. |
|FetchAsync<TResult>(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|异步获取任务结果. |返回任务结果列表. |
|FetchAsync(bool removeAfterFetch = false, bool helpWhileWaiting = false)|异步获取任务结果. |返回任务结果列表. |
|FetchAsync(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|异步获取任务结果. |返回任务结果列表. |
|Stop()|停止该组中的所有任务. |如果没有线程在运行, 则返回 `false`. |
|ForceStop()|强制停止该组中的所有任务. |如果没有线程在运行, 则返回 `false`. |
|Pause()|暂停该组中的所有任务. |返回不存在的任务的ID列表. |
|Resume()|恢复该组中的所有任务. |返回不存在的任务的ID列表. |
|Cancel()|取消该组中的所有任务. |返回不存在的任务的ID列表. |