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

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6899)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 2.718 ms | 0.0110 ms | 0.0091 ms |       - |       - |  31.46 KB |
| TestSmartThreadPool  | 2.826 ms | 0.0028 ms | 0.0026 ms | 42.9688 | 39.0625 | 554.72 KB |
| TestPowerThreadPool  | 2.793 ms | 0.0064 ms | 0.0060 ms | 31.2500 |  7.8125 | 428.31 KB |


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
| TestTask                |  46.58 ms | 0.246 ms | 0.230 ms |  37.43 KB |
| TestPowerThreadPool     |  46.48 ms | 0.151 ms | 0.126 ms |  263.8 KB |
| TestPowerThreadPoolSync | 325.98 ms | 1.151 ms | 1.077 ms |  57.59 KB |