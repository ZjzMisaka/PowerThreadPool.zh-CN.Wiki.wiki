## 单元测试

PowerThreadPool经过了[经过精心测试](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), 达到了

- \> 99.5% 测试覆盖率  
- 广泛使用Assert断言  

确保在各种情况下的稳健性和可靠性.


## 基准测试

### 报告
```

BenchmarkDotNet v0.14.0, Windows 10 (10.0.19044.2364/21H2/November2021Update)
Intel Core i7-8700 CPU 3.20GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET SDK 8.0.100
  [Host]     : .NET 8.0.0 (8.0.23.53103), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.0 (8.0.23.53103), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0     | Gen1    | Allocated  |
|--------------------- |---------:|----------:|----------:|---------:|--------:|-----------:|
| TestDotnetThreadPool | 4.033 ms | 0.0437 ms | 0.0388 ms |        - |       - |   31.46 KB |
| TestSmartThreadPool  | 4.604 ms | 0.0716 ms | 0.0598 ms |  85.9375 | 39.0625 |  554.73 KB |
| TestPowerThreadPool  | 4.963 ms | 0.0289 ms | 0.0226 ms | 195.3125 | 85.9375 | 1206.39 KB |

- .NET线程池具有最快的平均执行时间
- SmartThreadPool显示出相当的性能. 尽管比PowerThreadPool略快.
- PowerThreadPool提供的广泛特性集弥补了速度上的轻微折衷, 如[特性比较](Feature-Comparison)所述.