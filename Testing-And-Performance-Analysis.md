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
| TestDotnetThreadPool | 1.350 ms | 0.0234 ms | 0.0219 ms |  1.9531 |       - |  31.46 KB |
| TestSmartThreadPool  | 2.826 ms | 0.0037 ms | 0.0033 ms | 42.9688 | 39.0625 | 554.73 KB |
| TestPowerThreadPool  | 2.793 ms | 0.0068 ms | 0.0064 ms | 31.2500 |  7.8125 | 428.01 KB |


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
| TestTask                |  46.56 ms | 0.199 ms | 0.186 ms |  37.43 KB |
| TestPowerThreadPool     |  46.52 ms | 0.282 ms | 0.264 ms | 263.78 KB |
| TestPowerThreadPoolSync | 326.07 ms | 1.260 ms | 1.178 ms |  57.37 KB |