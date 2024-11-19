## 属性
**ImmediateRetry (立即重试) or Requeue (重新排队).**
```csharp
RetryBehavior RetryBehavior;
```
**Unlimited (无限重试) or Limited (有限重试).**
```csharp
RetryPolicy RetryPolicy;
```
**最大重试次数.**  
**如果RetryPolicy为Limited则启用.**
```csharp
int MaxRetryCount;
```
## 枚举
```csharp
enum RetryBehavior { ImmediateRetry, Requeue };
```
```csharp
enum RetryPolicy { Limited, Unlimited };
```