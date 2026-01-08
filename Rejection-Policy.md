## 概述

当线程池达到最大容量 (所有线程都在忙碌且工作队列已满) 时, 它无法立即接受新的工作项. 此时, 线程池必须决定如何处理额外的提交. 这由 **RejectOption** 设置控制, 包括队列大小限制和拒绝策略 (`RejectType`) . 

支持以下拒绝策略：

| 策略                    | 描述                                                                                   |
|-------------------------|----------------------------------------------------------------------------------------|
| **AbortPolicy**         | 线程池拒绝新工作, 并抛出 `WorkRejectedException` 异常.                                  |
| **CallerRunsPolicy**    | 调用线程同步执行该工作.                                                                |
| **DiscardPolicy**       | 新的工作项会被简单地丢弃而丢失.                                                       |
| **DiscardQueuedPolicy** | 已被入队的任务被丢弃, 为新任务腾出空间.                                        |

---

## 支持的拒绝策略

### 1. AbortPolicy

- **行为:**  
  当线程池已满时, 任何新的工作提交都会被拒绝, 并抛出 `WorkRejectedException` 异常. 
- **典型使用场景:**  
  适用于绝不能无声丢失任务, 并且调用方能够处理拒绝或背压的应用. 
- **效果:**  
  提交代码会立即收到异常. 

### 2. CallerRunsPolicy

- **行为:**  
  不再将新工作入队, 而是让调用提交方法的线程**同步地**执行该工作. 
- **典型使用场景:**  
  通过让调用方参与任务执行, 降低任务提交速率, 从而提供自然反馈和限流. 
- **效果:**  
  提交线程会阻塞, 直到工作完成. 

### 3. DiscardPolicy

- **行为:**  
  新的工作会**被静默丢弃**, 不会被执行或入队. 
- **典型使用场景:**  
  适用于在高负载下允许丢失任务的场景, 例如周期性状态更新或日志记录, 偶尔丢失并不重要. 
- **效果:**  
  任务丢失, **调用方不会收到通知**. 

### 4. DiscardQueuedPolicy

- **行为:**  
  已被入队的任务会被移除 (丢弃) , 新任务插入其位置. 
- **典型使用场景:**  
  当新任务比旧任务更重要时非常有用, 例如UI状态更新或最新传感器值. 
- **效果:**  
  最旧的队列任务被丢弃, 新任务被入队. 丢弃规则取决于队列实现, 例如基于优先级. 

---

## 策略配置

拒绝策略通过线程池选项的 `PowerPoolOption.RejectOption` 属性进行设置.   
包含如下内容：

- `ThreadQueueLimit` (int):  
  每个线程允许排队的最大任务数, 超过后触发拒绝策略. 
- `RejectType` (`AbortPolicy`, `CallerRunsPolicy`, `DiscardPolicy`, `DiscardQueuedPolicy`):  
  指定采用哪种拒绝策略. 

**示例:**  
```csharp
var options = new PowerPoolOption
{
    RejectOption = new RejectOption
    {
        ThreadQueueLimit = 100,
        RejectType = RejectType.AbortPolicy
    }
};
var pool = new PowerPool(options);
```

---

## 策略总结表

| 策略名称             | 抛出异常 | 静默丢弃 | 调用方执行 | 丢弃已入队任务 | 提交线程阻塞 |
|---------------------|:--------:|:--------:|:------------:|:--------------:|:--------------:|
| AbortPolicy         | √       | ×       | ×           | ×             | ×             |
| CallerRunsPolicy    | ×       | ×       | √           | ×             | √             |
| DiscardPolicy       | ×       | √       | ×           | ×             | ×             |
| DiscardQueuedPolicy | ×       | ×       | ×           | √             | ×             |

---

## 最佳实践

- 对于关键工作负载且不能接受任务丢失时, 使用 **AbortPolicy**. 
- 使用 **CallerRunsPolicy** 提供背压, 避免无限制排队. 
- 仅对非关键或冗余任务使用 **DiscardPolicy**. 
- 当希望保留当前的任务时, 使用 **DiscardQueuedPolicy**. 

---

## 相关事件

如果已附加处理器, 无论采用哪种策略, 每当工作项被拒绝时都会触发 `WorkRejected` 事件. 这样可以进行日志记录或自定义拒绝处理. 

如果一个工作项被丢弃了, 会触发 `WorkDiscarded` 事件.