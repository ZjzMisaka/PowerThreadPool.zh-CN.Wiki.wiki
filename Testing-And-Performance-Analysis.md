## 单元测试

PowerThreadPool经过了[经过精心测试](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), 达到了

- 100% 测试覆盖率  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
    [![Codecov](https://codecov.io/gh/ZjzMisaka/PowerThreadPool/graphs/tree.svg?token=9BXRESUAVX)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool) 
- 广泛使用Assert断言  

确保在各种情况下的稳健性和可靠性.

## [基准测试](https://github.com/ZjzMisaka/PowerThreadPool/actions/runs/35727057498)

> self-hosted runner (i5-14600KF)

### BenchmarkSyncWork
运行1,000个任务, 每个任务执行100,000次开平方计算  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-VWCXHI : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error    | StdDev   | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------- |---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestDotnetThreadPool | 13.04 ms | 0.255 ms | 0.226 ms |  1.00 |    0.02 |  32.13 KB |        1.00 |
| TestSmartThreadPool  | 12.91 ms | 0.039 ms | 0.033 ms |  0.99 |    0.02 | 555.02 KB |       17.27 |
| TestPowerThreadPool  | 12.89 ms | 0.040 ms | 0.033 ms |  0.99 |    0.02 | 488.74 KB |       15.21 |

### BenchmarkSyncShortWork
运行1,000,000个任务, 每个任务执行10次开平方计算  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-VWCXHI : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                 | Mean       | Error    | StdDev   | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|--------------------------------------- |-----------:|---------:|---------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestDotnetThreadPool                   |   174.2 ms |  3.41 ms |  5.69 ms |  1.00 |    0.05 |  2000.0000 | 1000.0000 |  30.52 MB |        1.00 |
| TestSmartThreadPool                    | 2,546.8 ms | 25.86 ms | 24.19 ms | 14.64 |    0.50 | 44000.0000 |         - | 534.19 MB |       17.50 |
| TestPowerThreadPool                    |   375.0 ms |  4.81 ms |  4.50 ms |  2.15 |    0.08 | 33000.0000 |         - |  400.1 MB |       13.11 |
| TestPowerThreadPoolDisableWorkTracking |   303.9 ms |  2.60 ms |  2.44 ms |  1.75 |    0.06 | 29000.0000 |         - | 353.01 MB |       11.57 |

### BenchmarkAsyncWork
运行50个任务, 每个任务包含3个 `await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-VWCXHI : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                       | Mean     | Error    | StdDev   | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------------------------- |---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestTask                     | 43.32 ms | 0.835 ms | 0.820 ms |  1.00 |    0.03 |  38.04 KB |        1.00 |
| TestPowerThreadPool          | 43.11 ms | 0.566 ms | 0.530 ms |  1.00 |    0.02 | 150.68 KB |        3.96 |
| TestPowerThreadPoolWaitAsync | 43.80 ms | 0.827 ms | 0.773 ms |  1.01 |    0.03 | 151.83 KB |        3.99 |


### BenchmarkAsyncShortWork
运行100,000个任务, 每个任务包含10个`await Task.Yield();`    
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-VWCXHI : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                          | Mean     | Error   | StdDev  | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|------------------------------------------------ |---------:|--------:|--------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestTask                                        | 200.6 ms | 2.17 ms | 1.82 ms |  1.00 |    0.01 |  1000.0000 |         - |  24.41 MB |        1.00 |
| TestPowerThreadPool                             | 134.3 ms | 2.69 ms | 4.77 ms |  0.67 |    0.02 | 37000.0000 | 4000.0000 | 446.42 MB |       18.28 |
| TestPowerThreadPoolWaitAsync                    | 134.8 ms | 2.64 ms | 2.59 ms |  0.67 |    0.01 | 37000.0000 | 5000.0000 | 442.33 MB |       18.12 |
| TestPowerThreadPoolWaitAsyncDisableWorkTracking | 129.2 ms | 2.56 ms | 5.05 ms |  0.64 |    0.03 | 36000.0000 | 4000.0000 | 435.43 MB |       17.83 |

### BenchmarkTotalExecutionTimeOfAllPriorityWork
先入队50个低优先级任务, 再用循环入队200个低, 中, 高优先级任务, 计算这600个任务的总完成时间.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-VWCXHI : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 206.5 ms | 4.03 ms | 7.17 ms |  1.00 |    0.05 |   1.73 MB |        0.87 |
| TestPriorityPropagatedViaPerPriorityLane  | 206.9 ms | 4.10 ms | 7.07 ms |  1.00 |    0.05 |   1.72 MB |        0.87 |
| TestPriorityPropagatedViaSyncContext      | 209.4 ms | 4.11 ms | 7.31 ms |  1.01 |    0.05 |   1.86 MB |        0.94 |
| TestPowerThreadPool                       | 207.2 ms | 3.99 ms | 6.44 ms |  1.00 |    0.04 |   1.97 MB |        1.00 |

### BenchmarkTotalExecutionTimeOfHighPriorityWork
先入队50个低优先级任务, 再用循环入队200个低, 中, 高优先级任务, 计算200个高优先级任务的总完成时间.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-VWCXHI : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean      | Error     | StdDev    | Median    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |----------:|----------:|----------:|----------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 205.82 ms |  4.108 ms |  8.754 ms | 206.39 ms |  2.37 |    0.20 |   1.67 MB |        1.28 |
| TestPriorityPropagatedViaPerPriorityLane  | 127.51 ms | 17.437 ms | 51.413 ms | 109.50 ms |  1.47 |    0.60 |   1.69 MB |        1.30 |
| TestPriorityPropagatedViaSyncContext      | 142.14 ms | 17.854 ms | 52.642 ms | 133.43 ms |  1.64 |    0.62 |   1.25 MB |        0.96 |
| TestPowerThreadPool                       |  87.22 ms |  2.249 ms |  6.194 ms |  86.98 ms |  1.00 |    0.10 |   1.31 MB |        1.00 |