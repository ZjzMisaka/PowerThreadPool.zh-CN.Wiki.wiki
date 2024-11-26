## 单元测试

PowerThreadPool经过了[经过精心测试](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), 达到了

- \> 99.5% 测试覆盖率  
- 广泛使用Assert断言  

确保在各种情况下的稳健性和可靠性.


## 基准测试

### 报告
```

BenchmarkDotNet v0.14.0, Windows 10 (10.0.19045.3570/22H2/2022Update)
13th Gen Intel Core i5-13400, 1 CPU, 16 logical and 10 physical cores
.NET SDK 9.0.100
  [Host]     : .NET 8.0.11 (8.0.1124.51707), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.11 (8.0.1124.51707), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0     | Gen1    | Allocated  |
|--------------------- |---------:|----------:|----------:|---------:|--------:|-----------:|
| TestDotnetThreadPool | 1.993 ms | 0.0167 ms | 0.0156 ms |        - |       - |   31.44 KB |
| TestSmartThreadPool  | 3.516 ms | 0.0034 ms | 0.0031 ms |  50.7813 | 23.4375 |  554.73 KB |
| TestPowerThreadPool  | 3.672 ms | 0.0120 ms | 0.0112 ms | 117.1875 | 62.5000 | 1199.31 KB |

- .NET线程池具有最快的平均执行时间
- SmartThreadPool显示出相当的性能. 尽管比PowerThreadPool略快.
- PowerThreadPool提供的广泛特性集弥补了速度上的轻微折衷, 如[特性比较](Feature-Comparison)所述.