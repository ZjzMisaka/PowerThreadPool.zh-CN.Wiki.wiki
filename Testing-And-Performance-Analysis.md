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

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.4061)
Unknown processor
.NET SDK 9.0.201
  [Host]     : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 1.354 ms | 0.0076 ms | 0.0063 ms |  1.9531 |       - |  31.45 KB |
| TestSmartThreadPool  | 2.820 ms | 0.0035 ms | 0.0031 ms | 46.8750 | 19.5313 |  601.6 KB |
| TestPowerThreadPool  | 2.826 ms | 0.0091 ms | 0.0085 ms | 35.1563 | 11.7188 | 470.68 KB |

### 异步报告
运行50个任务, `每个任务包含三个await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.4349)
Unknown processor
.NET SDK 9.0.201
  [Host]     : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2

```
| Method                  | Mean      | Error    | StdDev   | Allocated |
|------------------------ |----------:|---------:|---------:|----------:|
| TestTask                |  46.62 ms | 0.211 ms | 0.176 ms |  37.43 KB |
| TestPowerThreadPool     |  46.65 ms | 0.189 ms | 0.158 ms | 280.61 KB |
| TestPowerThreadPoolSync | 327.38 ms | 1.340 ms | 1.253 ms |  57.66 KB |