## 属性
**最大时间 (毫秒)**
```csharp
int Duration;
```
**如果ShouldStop被设为true, 当达到超时时间时将停止任务**  
默认值为true.  
```csharp
bool ShouldStop;
```
**如果ForceStop被设为true, 当达到超时时间时将调用 Thread.Interrupt()**  
默认值为false.  
```csharp
bool ForceStop;
```