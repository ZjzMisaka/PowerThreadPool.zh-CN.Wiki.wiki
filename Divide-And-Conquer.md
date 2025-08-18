## D&C 的最小化配置

对多数分治 (D&C) 工作负载, 建议使用: 
- LIFO 排队 (越接近递归前沿的工作先执行) 
- 单项窃取 (降低缓存抖动, 减少任务乒乓) 

示例: 
```csharp
PowerPoolOption options = new PowerPoolOption
{
    QueueType = QueueType.LIFO,
    StealOneWorkOnly = true,
};
```

- QueueType = LIFO 偏向深度优先执行, 这通常对分治递归树更有利. 
- StealOneWorkOnly = true 倡导窃取步骤 "窄而可预测" , 与递归拆分相契合. 

## 针对每个工作项的调度: WorkPlacementPolicy

控制每个工作项要放在哪里. 把它设置在每个 WorkOption 上 (这样不同分支可以使用不同策略) . 

可选策略: 
- PreferLocalWorker
  - 如果当前线程是池中的工作线程, 则把工作放入该线程的本地队列. 
  - 适用于在工作线程内部递归入队且希望保持局部性时. 
- PreferIdleThenLocal
  - 尝试分配给空闲工作线程, 若无, 则回退到本地 (如果可用) . 
  - 当存在空闲线程时, 是利于扩散工作的折中选择. 
- PreferIdleThenLeastLoaded (默认) 
  - 先尝试空闲线程, 否则选择排队项最少的工作线程 (跳过长时间运行的线程) . 
  - 当你需要超越本地亲和性的全局均衡时使用. 

示例: 
```csharp
var opt = new WorkOption<long>
{
    ShouldStoreResult = true,
    WorkPlacementPolicy = WorkPlacementPolicy.PreferLocalWorker
};

string id = pool.QueueWorkItem<long>(() => /* compute */, opt);
```

- 在池工作线程内运行的递归方法中, PreferLocalWorker 通常能带来最佳性能与局部性. 

## 窃取粒度: StealOneWorkOnly

- 为 true 时, 窃取者一次只窃取一个工作项. 
- 对分治树建议开启, 以减少任务在工作线程间过度迁移. 

在池上设置: 
```csharp
var options = new PowerPoolOption
{
    StealOneWorkOnly = true
};
```

## 等待时的帮助执行: helpWhileWaiting

当调用方因等待而阻塞时, 可以通过执行可用工作来 "帮助" 池推进. 这能减少空转时间并降低开销. 

适用位置: 
- PowerPool.Wait(helpWhileWaiting: true)
- Work.Wait(helpWhileWaiting: true)
- Fetch<TResult>(id, removeAfterFetch: ..., helpWhileWaiting: true)
- Fetch<TResult>(IEnumerable<string>, ...)
- Group.Wait(helpWhileWaiting: true)
- Group.Fetch(..., helpWhileWaiting: true)

示例: 
```csharp
// 在帮助执行的同时等待整个池完成: 
pool.Wait(helpWhileWaiting: true);

// 在帮助执行的同时获取结果: 
var res = pool.Fetch<long>(someId, removeAfterFetch: false, helpWhileWaiting: true);
long value = res.Result;
```

- 当前线程在等待期间会尝试执行工作 (通过工作窃取) . 
- 对自顶向下的分治尤为有用: 调用者提交子问题后随即等待. 

## 适合的递归模式

下面是拆分问题与合并结果的常见模式. 它们是模板而非完整程序. 

### 异步入队一侧, 另一侧就地计算, 然后带帮助地 Fetch
```csharp
long Solve(int l, int r)
{
    if (r - l + 1 <= cutoff) return ComputeDirect(l, r);

    int m = (l + r) >> 1;

    var opt = new WorkOption<long>
    {
        ShouldStoreResult = true,
        WorkPlacementPolicy = WorkPlacementPolicy.PreferLocalWorker
    };

    // 入队一侧
    string rightId = pool.QueueWorkItem(() => Solve(m + 1, r), opt);

    // 另一侧就地计算
    long left = Solve(l, m);

    // 获取结果并在等待时提供帮助
    long right = pool.Fetch<long>(rightId, removeAfterFetch: false, helpWhileWaiting: true).Result;

    return left + right;
}
```

### 完全在池内: 顶层工作入队递归, 主线程带帮助地等待
```csharp
string rootId = pool.QueueWorkItem<long>(() => Solve(0, n - 1), new WorkOption<long>
{
    ShouldStoreResult = true,
    WorkPlacementPolicy = WorkPlacementPolicy.PreferIdleThenLocal
});

// 在等待所有工作完成时提供帮助
pool.Wait(helpWhileWaiting: true);

// 获取最终结果 (此处也可传 helpWhileWaiting: true) 
long total = pool.Fetch<long>(rootId, removeAfterFetch: false, helpWhileWaiting: true).Result;
```

### 工作线程内的等待
- 若你在工作线程内阻塞并希望降低停滞, 可在 Fetch 时使用 helpWhileWaiting: true. 
- 搭配 WorkPlacementPolicy.PreferLocalWorker 保持派生子问题的邻近性. 

## 分组与结果存储

在分治中, 你常会: 
- 存储子结果: 在 WorkOption 中设置 ShouldStoreResult = true, 以便之后通过 ID Fetch. 
- 可选地使用 Group 管理一个子树. 

示例: 
```csharp
string groupName = "AAA";
var opt = new WorkOption<long>
{
    Group = groupName,
    ShouldStoreResult = true,
    WorkPlacementPolicy = WorkPlacementPolicy.PreferLocalWorker
};

string id = pool.QueueWorkItem<long>(() => /* subproblem */, opt);

// 之后
var grp = pool.GetGroup(groupName);
grp.Wait(helpWhileWaiting: true);
var results = grp.Fetch<long>(removeAfterFetch: false, helpWhileWaiting: true);
```

- 如果无需稍后通过 ID 获取子结果, 可以直接就地计算而非入队. 
- 在结果合成时, 可将最终合并步骤作为一个工作入队 (且 ShouldStoreResult = true) , 或根据流程就地计算. 

## 实用配方

- 对递归密集的任务, 使用 QueueType.LIFO + PreferLocalWorker. 
- 每次拆分最多只入队一侧, 另一侧就地计算, 以限制入队量. 
- 在分治流程中的阻塞等待与获取操作, 一律设置 helpWhileWaiting: true. 
- 使用 StealOneWorkOnly = true, 避免在工作线程之间移动过多任务. 
- 设定合理的截止阈值 (cutoff) , 避免将任务过度拆分成微小任务. 
- 如果调用方在池外, 提交顶层任务后优先使用 pool.Wait(helpWhileWaiting: true). 
- 如果在工作线程内等待, 使用 Fetch(..., helpWhileWaiting: true) 并配合 PreferLocalWorker 以保持局部性. 

## 该做与不该做

该做: 
- 对需要稍后通过 ID 获取的子问题, 设置 ShouldStoreResult = true. 
- 在分治管线中, 只要发生阻塞就使用 helpWhileWaiting: true. 
- 根据调用来源 (工作线程内或外) 谨慎选择 WorkPlacementPolicy. 

不该做: 
- 不要在每一层无差别地同时入队两个分支, 优先采用 "单侧入队 + 单侧就地计算" . 
- 对于深度递归的分治, 不要设置 QueueType = FIFO, 除非有明确理由, LIFO 通常更好. 
- 不要忘记传递 helpWhileWaiting: true, 否则会错失协作推进带来的收益. 