## 属性
**事件触发之间的时间间隔 (毫秒).**
```csharp
double Interval;
```
**达到间隔时触发, 但仅当线程池处于运行状态时触发.**
```csharp
Action<RunningTimerElapsedEventArgs> Elapsed;
```