## 单元测试

PowerThreadPool经过了[经过精心测试](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), 达到了

- 100% 测试覆盖率  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- 广泛使用Assert断言  

确保在各种情况下的稳健性和可靠性.


## 基准测试

### 同步报告
运行1000个任务, 每个任务执行100000次开平方计算  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6584)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 1.357 ms | 0.0119 ms | 0.0111 ms |  1.9531 |       - |  31.46 KB |
| TestSmartThreadPool  | 2.821 ms | 0.0045 ms | 0.0042 ms | 46.8750 | 19.5313 |  601.6 KB |
| TestPowerThreadPool  | 2.795 ms | 0.0055 ms | 0.0051 ms | 35.1563 |  7.8125 | 451.46 KB |


### 异步报告
运行50个任务, `每个任务包含三个await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6584)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method                  | Mean      | Error    | StdDev   | Allocated |
|------------------------ |----------:|---------:|---------:|----------:|
| TestTask                |  46.47 ms | 0.266 ms | 0.235 ms |  37.43 KB |
| TestPowerThreadPool     |  46.42 ms | 0.288 ms | 0.270 ms | 263.94 KB |
| TestPowerThreadPoolSync | 325.16 ms | 1.714 ms | 1.604 ms |  57.41 KB |