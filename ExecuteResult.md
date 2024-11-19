## Properties
[Get only] **Work id.**
```csharp
string ID;
```
[Get only] **Result of the work.**
```csharp
TResult Result;
```
[Get only] **Status of the work.**
```csharp
Status Status;
```
[Get only] **If failed, the exception will be stored here.**
```csharp
Exception Exception;
```
[Get only] **Queue datetime.**
```csharp
DateTime QueueDateTime;
```
[Get only] **Start datetime.**
```csharp
public DateTime StartDateTime;
```
[Get only] **End datetime.**
```csharp
public DateTime EndDateTime;
```
[Get only] **Retry information.**
```csharp
public RetryInfo RetryInfo;
```
## Enums
```csharp
enum Status { Succeed, Failed, Canceled, Stopped, ForceStopped };
```