## Properties
**The amount of time a thread is kept alive after it finishes execution (ms).**  
**If a new work is received within this time, the thread is reused; otherwise, it is destroyed.**  
```csharp
int KeepAliveTime;
```
**The minimum number of threads that the thread pool should maintain at all times.**  
```csharp
int MinThreads;
```