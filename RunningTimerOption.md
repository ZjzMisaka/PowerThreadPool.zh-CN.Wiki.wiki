## Properties
**The time, in milliseconds, between events.**
```csharp
double Interval;
```
**Occurs when the interval elapses, but only if the thread pool is in the Running state.**
```csharp
Action<RunningTimerElapsedEventArgs> Elapsed;
```