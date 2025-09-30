## Properties
[只读] **任务id.**
```csharp
WorkID ID;
```
[只读] **任务的返回值.**
```csharp
TResult Result;
```
[只读] **任务的状态.**
```csharp
Status Status;
```
[Get only] **是否未找到结果.**
```csharp
bool IsNotFound;
```
[只读] **如果执行失败, 将会在此存放异常.**
```csharp
Exception Exception;
```
[只读] **开始排队时间.**
```csharp
DateTime QueueDateTime;
```
[只读] **开始执行时间.**
```csharp
public DateTime StartDateTime;
```
[只读] **结束执行时间.**
```csharp
public DateTime EndDateTime;
```
[只读] **重试信息.**
```csharp
public RetryInfo RetryInfo;
```
## 枚举
```csharp
enum Status { Succeed, Failed, Canceled, Stopped, ForceStopped };
```