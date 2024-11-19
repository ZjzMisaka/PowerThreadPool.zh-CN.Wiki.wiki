## Properties
[Get only] **Current retry count.**
```csharp
int CurrentRetryCount;
```
[Get only] **Max retry count. Same as RetryOption.MaxRetryCount.**
```csharp
int MaxRetryCount;
```
[Get only] **Unlimited or Limited. Same as RetryOption.RetryPolicy.**
```csharp
RetryPolicy RetryPolicy;
```
**If set to true, even if the retry count is not full or unlimited, subsequent retries will be aborted.**
```csharp
bool StopRetry;
```