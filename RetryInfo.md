## Properties
[Get only] **当前重试次数.**
```csharp
int CurrentRetryCount;
```
[Get only] **最大重试次数. 与RetryOption.MaxRetryCount相同.**
```csharp
int MaxRetryCount;
```
[Get only] **是否存在限制. 与RetryOption.RetryPolicy相同.**
```csharp
RetryPolicy RetryPolicy;
```
**如果设为true, 即使重试次数未满或者是无限重试, 后续重试都将被中止.**
```csharp
bool StopRetry;
```