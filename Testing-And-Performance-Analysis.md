## 单元测试

PowerThreadPool经过了[经过精心测试](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), 达到了

- 100% 测试覆盖率  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
    [![Codecov](https://codecov.io/gh/ZjzMisaka/PowerThreadPool/graphs/tree.svg?token=9BXRESUAVX)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool) 
- 广泛使用Assert断言  

确保在各种情况下的稳健性和可靠性.


## 基准测试

### BenchmarkSyncWork
运行1,000个任务, 每个任务执行100,000次开平方计算  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|--------------------- |---------:|--------:|--------:|------:|----------:|------------:|
| TestDotnetThreadPool | 133.3 ms | 0.61 ms | 0.57 ms |  1.00 |  32.16 KB |        1.00 |
| TestSmartThreadPool  | 133.8 ms | 0.40 ms | 0.34 ms |  1.00 | 555.17 KB |       17.26 |
| TestPowerThreadPool  | 134.1 ms | 0.68 ms | 0.63 ms |  1.01 | 819.65 KB |       25.49 |

### BenchmarkSyncShortWork
运行1,000,000个任务, 每个任务执行10次开平方计算  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean        | Error     | StdDev     | Median     | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|--------------------- |------------:|----------:|-----------:|-----------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestDotnetThreadPool |    98.95 ms |  1.963 ms |   4.268 ms |   100.4 ms |  1.00 |    0.06 |  1000.0000 |         - |  30.52 MB |        1.00 |
| TestSmartThreadPool  | 1,289.04 ms | 42.017 ms | 123.228 ms | 1,289.0 ms | 13.05 |    1.38 | 33000.0000 | 8000.0000 | 541.14 MB |       17.73 |
| TestPowerThreadPool  |   685.10 ms | 13.663 ms |  22.449 ms |   672.8 ms |  6.94 |    0.39 | 41000.0000 |         - | 661.65 MB |       21.68 |

### BenchmarkAsyncWork
运行50个任务, 每个任务包含3个 `await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method              | Mean     | Error    | StdDev   | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|-------------------- |---------:|---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestTask            | 42.32 ms | 2.291 ms | 6.755 ms | 44.25 ms |  1.03 |    0.23 |  38.04 KB |        1.00 |
| TestPowerThreadPool | 41.51 ms | 1.781 ms | 5.166 ms | 42.64 ms |  1.01 |    0.20 | 170.35 KB |        4.48 |


### BenchmarkAsyncShortWork
运行10,000个任务, 每个任务包含1个`await Task.Yield();`    
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method              | Mean      | Error     | StdDev    | Median    | Ratio | RatioSD | Gen0      | Allocated | Alloc Ratio |
|-------------------- |----------:|----------:|----------:|----------:|------:|--------:|----------:|----------:|------------:|
| TestTask            |  3.255 ms | 0.0142 ms | 0.0119 ms |  3.257 ms |  1.00 |    0.00 |         - |   2.44 MB |        1.00 |
| TestPowerThreadPool | 14.788 ms | 2.1516 ms | 6.3439 ms | 11.714 ms |  4.54 |    1.94 | 1000.0000 |  15.98 MB |        6.54 |

### BenchmarkTotalExecutionTimeOfAllPriorityWork
先入队50个低优先级任务, 再用循环入队200个低, 中, 高优先级任务, 计算这600个任务的总完成时间.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 992.7 ms | 3.12 ms | 2.92 ms |  1.00 |   1.58 MB |        0.73 |
| TestPriorityPropagatedViaPerPriorityLane  | 994.1 ms | 3.22 ms | 3.01 ms |  1.00 |   1.74 MB |        0.80 |
| TestPriorityPropagatedViaSyncContext      | 992.9 ms | 4.73 ms | 4.42 ms |  1.00 |   1.59 MB |        0.73 |
| TestPowerThreadPool                       | 990.6 ms | 3.12 ms | 2.60 ms |  1.00 |   2.17 MB |        1.00 |

### BenchmarkTotalExecutionTimeOfHighPriorityWork
先入队50个低优先级任务, 再用循环入队200个低, 中, 高优先级任务, 计算200个高优先级任务的总完成时间.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev    | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|----------:|---------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 972.5 ms | 19.36 ms |  40.41 ms | 988.0 ms |  3.12 |    0.13 |   1.66 MB |        1.43 |
| TestPriorityPropagatedViaPerPriorityLane  | 694.3 ms | 47.86 ms | 141.11 ms | 681.2 ms |  2.22 |    0.45 |   1.56 MB |        1.34 |
| TestPriorityPropagatedViaSyncContext      | 717.1 ms | 44.23 ms | 130.41 ms | 697.3 ms |  2.30 |    0.42 |   1.35 MB |        1.16 |
| TestPowerThreadPool                       | 312.2 ms |  4.04 ms |   3.16 ms | 312.8 ms |  1.00 |    0.01 |   1.16 MB |        1.00 |