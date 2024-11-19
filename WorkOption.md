## Properties
**The custom work ID. If set to null, the thread pool will use a Guid as the work ID.**
```csharp
string CustomWorkID;
```
**The group name of the work.**
```csharp
string Group;
```
**The maximum amount of time the work is allowed to run before it is terminated.**
```csharp
TimeoutOption Timeout;
```
**The callback function that is called when the work finishes execution.**
```csharp
Action<ExecuteResult<TResult>> Callback;
```
**The priority level of the work. Higher priority works are executed before lower priority works.**
```csharp
int WorkPriority;
```
**Specifies the scheduling priority of a System.Threading.Thread.**
```csharp
ThreadPriority ThreadPriority;
```
**Get/Set backgroundness of thread in thread pool.**
```csharp
bool IsBackground;
```
**A set of works that this work depends on. This work will not start until all dependent works have completed execution.**
```csharp
ConcurrentSet<string> Dependents;
```
**Is [long running work](Thread-Pool-Sizing#thread-starvation).**
```csharp
bool LongRunning;
```
**Retry the work if execute failed.**
```csharp
RetryOption RetryOption;
```
**Should storage the work result.**
```csharp
bool StorageResult;
```