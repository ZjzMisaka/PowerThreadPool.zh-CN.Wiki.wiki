## Properties
**PowerPoolOption**
```csharp
PowerPoolOption PowerPoolOption;
```
**Indicates whether to perform pool idle check**
```csharp
bool EnablePoolIdleCheck;
```
[Get only]  
**Thread pool is running or not**
```csharp
bool PoolRunning;
```
[Get only]  
**Thread pool is stopping (when user call Stop(...)) or not.**  
**When thread pool idled, PoolStopping becomes false.**  
```csharp
bool PoolStopping;
```
[Get only]  
**Idle worker count**
```csharp
int IdleWorkerCount;
```
[Get only]  
**Waiting work count**
```csharp
int WaitingWorkCount;
```
[Get only]  
**ID list of waiting works**
```csharp
IEnumerable<string> WaitingWorkList;
```
[Get only]  
**Failed work count**  
Will be reset to zero when the thread pool starts again
```csharp
int FailedWorkCount;
```
[Get only]  
**ID list of failed works**  
Will be cleared when the thread pool starts again
```csharp
IEnumerable<string> FailedWorkList;
```
[Get only]  
**Running worker count**
```csharp
int RunningWorkerCount;
```
[Get only]  
**Alive worker count**
```csharp
int AliveWorkerCount;
```
[Get only]  
**Long running worker count**
```csharp
int LongRunningWorkerCount;
```
[Get only]  
**The total time spent in the queue (ms).**  
Will be reset when the thread pool starts again.
```csharp
long TotalQueueTime;
```
[Get only]  
**The total time taken for execution (ms).**  
Will be reset when the thread pool starts again.
```csharp
long TotalExecuteTime;
```
[Get only]  
**The average time spent in the queue (ms).**  
Will be reset when the thread pool starts again.
```csharp
long AverageQueueTime;
```
[Get only]  
**The average time taken for execution (ms).**  
Will be reset when the thread pool starts again.
```csharp
long AverageExecuteTime;
```
[Get only]  
**The average elapsed time from start queue to finish (ms).**  
Will be reset when the thread pool starts again.
```csharp
long AverageElapsedTime;
```
[Get only]  
**The total elapsed time from start queue to finish (ms).**  
Will be reset when the thread pool starts again.
```csharp
long TotalElapsedTime;
```
[Get only]  
**Pool runtime duration.**  
Will be reset when the thread pool starts again.  
```csharp
TimeSpan RuntimeDuration;
```
## Events
```csharp
event EventHandler<EventArgs> PoolStarted;
```
```csharp
event EventHandler<PoolIdledEventArgs> PoolIdled;
```
```csharp
event <RunningWorkerCountChangedEventArgs> RunningWorkerCountChanged;
```
```csharp
event EventHandler<WorkStartedEventArgs> WorkStarted;
```
```csharp
event EventHandler<WorkEndedEventArgs> WorkEnded;
```
```csharp
event EventHandler<EventArgs>PoolTimedOut;
```
```csharp
event EventHandler<WorkTimedOutEventArgs>WorkTimedOut;
```
```csharp
event EventHandler<WorkStoppedEventArgs> WorkStopped;
```
```csharp
event EventHandler<WorkCanceledEventArgs> WorkCanceled;
```
```csharp
event EventHandler<ErrorOccurredEventArgs> ErrorOccurred;
```
## Methods
**Read the [API Summary](API-Summary) here.**
### QueueWorkItem
```csharp
string QueueWorkItem<T1>(Action<T1> action, T1 param1, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1>(Action<T1> action, T1 param1, WorkOption option);
string QueueWorkItem<T1, T2>(Action<T1, T2> action, T1 param1, T2 param2, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1, T2>(Action<T1, T2> action, T1 param1, T2 param2, WorkOption option);
string QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3> action, T1 param1, T2 param2, T3 param3, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3> action, T1 param1, T2 param2, T3 param3, WorkOption option);
string QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4> action, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4> action, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
string QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
string QueueWorkItem(Action action, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem(Action action, WorkOption option);
string QueueWorkItem(Action<object[]> action, object[] param, Action<ExcuteResult<object>> callBack = null);
string QueueWorkItem(Action<object[]> action, object[] param, WorkOption option);
string QueueWorkItem<T1, TResult>(Func<T1, TResult> function, T1 param1, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, TResult>(Func<T1, TResult> function, T1 param1, WorkOption option);
string QueueWorkItem<T1, T2, TResult>(Func<T1, T2, TResult> function, T1 param1, T2 param2, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, T2, TResult>(Func<T1, T2, TResult> function, T1 param1, T2 param2, WorkOption option);
string QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, TResult> function, T1 param1, T2 param2, T3 param3, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, TResult> function, T1 param1, T2 param2, T3 param3, WorkOption option);
string QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
string QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
string QueueWorkItem<TResult>(Func<TResult> function, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<TResult>(Func<TResult> function, WorkOption option);
string QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, Action<ExcuteResult<TResult>> callBack = null);
string QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, WorkOption option);
```
### Control
```csharp
void PauseIfRequested();
void StopIfRequested(Func<bool> beforeStop = null);
bool CheckIfRequestedStop();
void Wait();
bool Wait(string id);
List<string> Wait(IEnumerable<string> idList);
async Task WaitAsync();
async Task<bool> WaitAsync(string id);
async Task<IEnumerable<string>> WaitAsync(IEnumerable<string> idList);
ExecuteResult<TResult> Fetch<TResult>(string id, bool removeAfterFetch = false);
ExecuteResult<object> Fetch(string id, bool removeAfterFetch = false);
List<ExecuteResult<TResult>> Fetch<TResult>(IEnumerable<string> idList, bool removeAfterFetch = false);
List<ExecuteResult<object>> Fetch(IEnumerable<string> idList, bool removeAfterFetch = false);
List<ExecuteResult<TResult>> Fetch<TResult>(Func<ExecuteResult<TResult>, bool> predicate, bool removeAfterFetch = false);
async Task<ExecuteResult<TResult>> FetchAsync<TResult>(string id, bool removeAfterFetch = false);
async Task<ExecuteResult<object>> FetchAsync(string id, bool removeAfterFetch = false);
async Task<List<ExecuteResult<TResult>>> FetchAsync<TResult>(IEnumerable<string> idList, bool removeAfterFetch = false);
async Task<List<ExecuteResult<object>>> FetchAsync(IEnumerable<string> idList, bool removeAfterFetch = false);
bool Stop(bool forceStop = false);
bool Stop(string id, bool forceStop = false);
List<string> Stop(IEnumerable<string> idList, bool forceStop = false);
void Pause();
bool Pause(string id);
List<string> Pause(IEnumerable<string> idList);
void Resume(bool resumeWorkPausedByID = false);
bool Resume(string id);
List<string> Resume(IEnumerable<string> idList);
void Cancel();
bool Cancel(string id);
List<string> Cancel(IEnumerable<string> idList);
```
### Group
```csharp
Group GetGroup(string groupName);
IEnumerable<string> GetGroupMemberList(string groupName);
bool AddWorkToGroup(string groupName, string workID);
bool RemoveWorkFromGroup(string groupName, string workID);
void SetGroupRelation(string parentGroup, string childGroup);
bool RemoveGroupRelation(string parentGroup, string childGroup = null);
void ResetGroupRelation();
```
### Parallel
```csharp
Group For(int start, int end, Action<int> body, int step = 1, string groupName = null);
Group For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null);
Group For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null);
Group ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null);
Group ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null);
```
### Other
```csharp
void ClearResultStorage();
void ClearResultStorage(string workID);
void ClearResultStorage(IEnumerable<string> workIDList);
void ClearFailedWorkRecord();
void Dispose();
```