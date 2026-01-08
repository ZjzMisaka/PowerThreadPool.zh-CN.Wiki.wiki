## 属性
**线程队列限制.**  
**如果队列满了, 就会启用拒绝策略.**
```csharp
int ThreadQueueLimit;
```
**拒绝策略类型.**
```csharp
RejectType RejectType;
```
## 枚举
```csharp
enum RejectType { AbortPolicy, CallerRunsPolicy, DiscardPolicy, DiscardQueuedPolicy };
```