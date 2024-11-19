Many fields in the PowerPool class represent the current state of the thread pool, such as the number of active threads.
[Get only]  
**Thread pool is running or not**
```csharp
bool PoolRunning;
```
[Get only]  
**Thread pool is stopping (when user call Stop(...)) or not.**  
When thread pool idled, PoolStopping becomes false.  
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