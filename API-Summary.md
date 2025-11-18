|名称|摘要|结果|
|---|---|---|
|QueueWorkItem<...>(...)|将任务加入队列等待执行. |任务ID|
|QueueWorkItemAsync<...>(...)|将异步任务加入队列等待执行. |任务ID|
|PauseIfRequested()|在任务逻辑中调用此函数, 当用户调用 Pause(...) 时可以暂停. |-|
|StopIfRequested(Func<bool> beforeStop = null)|在任务逻辑中调用此函数, 当用户调用 Stop(...) 时可以停止. <br>为了退出逻辑, 函数会抛出一个 PowerThreadPool.Exceptions.WorkStopException. 不要捕获该异常. <br>如果不希望以这种方式退出逻辑 (例如, 有一些非托管资源需要在退出前释放) , 建议使用 CheckIfRequestedStop. |-|
|CheckIfRequestedStop()|在任务逻辑中调用此函数, 检查是否请求停止 (如果用户调用 Stop(...)) . <br>若返回 true, 你可以执行一些预操作 (如释放非托管资源) , 然后安全退出逻辑. |是否请求停止|
|Wait(bool helpWhileWaiting = false)|阻塞调用线程, 直到所有任务结束. |-|
|Wait(CancellationToken cancellationToken, bool helpWhileWaiting = false)|阻塞调用线程, 直到所有任务结束. |-|
|Wait(WorkID id, bool helpWhileWaiting = false)|阻塞调用线程, 直到指定任务结束. |如果任务未运行则返回 false|
|Wait(WorkID id, CancellationToken cancellationToken, bool helpWhileWaiting = false)|阻塞调用线程, 直到指定任务结束. |如果任务未运行则返回 false|
|Wait(IEnumerable<WorkID> idList, bool helpWhileWaiting = false)|阻塞调用线程, 直到指定的任务结束. |返回一个未运行任务的ID列表|
|Wait(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool helpWhileWaiting = false)|阻塞调用线程, 直到指定的任务结束. |返回一个未运行任务的ID列表|
|WaitAsync(bool helpWhileWaiting = false)|异步阻塞调用线程, 直到所有任务结束. |Task|
|WaitAsync(CancellationToken cancellationToken, bool helpWhileWaiting = false)|异步阻塞调用线程, 直到所有任务结束. |Task|
|WaitAsync(WorkID id, bool helpWhileWaiting = false)|异步阻塞调用线程, 直到指定任务结束. |(Task) 如果任务未运行则返回 false|
|WaitAsync(WorkID id, CancellationToken cancellationToken, bool helpWhileWaiting = false)|异步阻塞调用线程, 直到指定任务结束. |(Task) 如果任务未运行则返回 false|
|WaitAsync(IEnumerable<WorkID> idList, bool helpWhileWaiting = false)|异步阻塞调用线程, 直到指定的任务结束. |(Task) 返回一个未运行任务的ID列表|
|WaitAsync(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool helpWhileWaiting = false)|异步阻塞调用线程, 直到指定的任务结束. |(Task) 返回一个未运行任务的ID列表|
|Fetch<TResult>(WorkID id, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |任务结果|
|Fetch<TResult>(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |任务结果|
|Fetch(WorkID id, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |任务结果|
|Fetch(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |任务结果|
|Fetch<TResult>(IEnumerable<WorkID> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |任务结果|
|Fetch<TResult>(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |任务结果|
|Fetch(IEnumerable<WorkID> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |任务结果|
|Fetch(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|获取任务结果. |任务结果|
|Fetch<TResult>(Func<ExecuteResult<TResult>, bool> predicate, bool removeAfterFetch = false, bool helpWhileWaiting = false)|根据条件获取任务结果. |返回一个任务结果列表|
|FetchAsync<TResult>(WorkID id, bool removeAfterFetch = false)|异步获取任务结果. |(Task) 任务结果|
|FetchAsync<TResult>(CancellationToken cancellationToken, WorkID id, bool removeAfterFetch = false)|异步获取任务结果. |(Task) 任务结果|
|FetchAsync(WorkID id, bool removeAfterFetch = false)|异步获取任务结果. |(Task) 任务结果|
|FetchAsync(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false)|异步获取任务结果. |(Task) 任务结果|
|FetchAsync<TResult>(IEnumerable<WorkID> idList, bool removeAfterFetch = false)|异步获取任务结果. |(Task) 任务结果|
|FetchAsync<TResult>(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false)|异步获取任务结果. |(Task) 任务结果|
|FetchAsync(IEnumerable<WorkID> idList, bool removeAfterFetch = false)|异步获取任务结果. |(Task) 任务结果|
|FetchAsync(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false)|异步获取任务结果. |(Task) 任务结果|
|Stop()|停止所有任务. |如果没有线程运行则返回 false|
|ForceStop()|强制停止所有任务. 将调用 Thread.Interrupt(). |如果没有线程运行则返回 false|
|Stop(WorkID id)|根据 ID 停止任务. |如果任务不存在或已完成则返回 false|
|ForceStop(WorkID id)|根据 ID 强制停止任务. 将调用 Thread.Interrupt(). |如果任务不存在或已完成则返回 false|
|Stop(IEnumerable<WorkID> idList)|根据 ID 列表停止任务. |返回一个不存在或未完成任务的 ID 列表|
|ForceStop(IEnumerable<WorkID> idList)|根据 ID 列表强制停止任务. 将调用 Thread.Interrupt(). |返回一个不存在或未完成任务的 ID 列表|
|Pause()|暂停所有线程. |-|
|Pause(WorkID id)|根据 ID 暂停线程. |如果任务 ID 存在|
|Pause(IEnumerable<WorkID> idList)|根据 ID 列表暂停线程. |返回一个不存在任务的 ID 列表|
|Resume(bool resumeThreadPausedById = false)|恢复所有线程. |-|
|Resume(WorkID id)|根据 ID 恢复线程. |如果任务 ID 存在|
|Resume(IEnumerable<WorkID> idList)|根据 ID 列表恢复线程. |返回一个不存在任务的 ID 列表|
|Cancel()|取消所有未开始运行的任务. |-|
|Cancel(WorkID id)|取消指定 ID 的任务 (如果任务尚未开始运行) . |是否成功|
|GetGroup()|获取组对象. |组对象|
|GetGroupMemberList()|获取组的所有成员. |任务 ID 列表|
|AddWorkToGroup(string groupName, WorkID workID)|将任务添加到组. |如果任务不存在则返回 false. <br />修改 WorkOption.Group. |
|RemoveWorkFromGroup(string groupName, WorkID workID)|从组中移除任务. |如果任务或组不存在, 或任务不属于该组, 则返回 false. |
|SetGroupRelation(string parentGroup, string childGroup)|设置组关系. |-|
|RemoveGroupRelation(string parentGroup, string childGroup = null)|移除组关系. |是否成功|
|ResetGroupRelation()|重置组关系. |-|
|For(int start, int end, Action<int> body, int step = 1, string groupName = null)|创建一个并行循环, 执行从 start 到 end 的迭代. |组对象|
|ForAsync(int start, int end, Func<int, Task> body, int step = 1, string groupName = null)|创建一个并行循环, 执行从 start 到 end 的迭代. |组对象|
|For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null)|创建一个并行循环, 执行从 start 到 end 的迭代. |组对象|
|ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, Task> body, int step = 1, string groupName = null)|创建一个并行循环, 执行从 start 到 end 的迭代. |组对象|
|For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null)|创建一个并行循环, 执行从 start 到 end 的迭代. |组对象|
|ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, int, Task> body, int step = 1, string groupName = null)|创建一个并行循环, 执行从 start 到 end 的迭代. |组对象|
|ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null)|为源集合中的每个元素创建一个并行循环, 执行指定操作. |组对象|
|ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, Task> body, string groupName = null)|为源集合中的每个元素创建一个并行循环, 执行指定操作. |组对象|
|ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null)|为源集合中的每个元素创建一个并行循环, 执行指定操作. |组对象|
|ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, int, Task> body, string groupName = null)|为源集合中的每个元素创建一个并行循环, 执行指定操作. |组对象|
|Watch<TSource>(ConcurrentObservableCollection<TSource> source, Action<TSource> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)|监控一个可观察的集合（observable collection）并通过指定的操作处理集合中的每个元素.|Group object|
|WatchAsync<TSource>(ConcurrentObservableCollection<TSource> source, Func<TSource, Task> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)|监控一个可观察的集合（observable collection）并通过指定的操作处理集合中的每个元素.|Group object|
|StopWatching<TSource>(ConcurrentObservableCollection<TSource> source, bool keepRunning = false)|停止监控可观察集合的变化.||
|ForceStopWatching<TSource>(ConcurrentObservableCollection<TSource> source, bool keepRunning = false)|强制停止监控可观察集合的变化.||
|Start()|开始运行线程池 (仅当PowerPoolOption.StartSuspended为true时)||
|ClearResultStorage()|清除结果存储区. |-|
|ClearResultStorage(WorkID workID)|清除指定任务 ID 的结果存储区. |-|
|ClearResultStorage(IEnumerable<WorkID> workIDList)|清除指定任务 ID 列表的结果存储区. |-|
|ClearFailedWorkRecord()|清除失败的任务记录. |-|
|Dispose()|尝试停止, 强制停止并终止所有任务线程. |-|