PTP使用细粒度的状态机的原子变化来避免锁的使用, 此文档可以协助开发者了解其运作, 以减少开发难度.  
大部分为基于CAS的乐观并发控制, 即CAS失败后直接跳过/进行恢复, 少数为自旋等待. 自旋等待所等待的逻辑需是瞬时操作.  
PTP的状态机基本 (实际上是全部) 仅在意其最终状态, 因此无需考虑ABA问题.  

## PowerPool状态机

|状态机|说明|值|
|----|----|----|
|PoolState|线程池自身的运行状态|NotRunning (Default), IdleChecked, Running|
|CanCreateNewWorker|在创建线程时进行节流, 防止并发下创建过多线程|Allowed (Default), NotAllowed|
|CanDeleteRedundantWorker|在线程超限需要销毁线程时进行节流, 防止并发下销毁不必要的线程|Allowed (Default), NotAllowed|

### PoolState

|触发事件|状态变化|如果CAS失败|前置依赖|
|----|----|----|----|
|完成PoolIdled事件和其他清理工作时|NotRunning (CAS)|直接跳过|IdleChecked|
|运行中检测到无任何运行中Worker、异步任务及正在进行的入队操作时|IdleChecked (CAS), 双重检查: 若计数器不再归零则回退为Running|若线程池已为NotRunning, 则尝试重新发布WaitAll信号 (见下一行); 否则直接跳过||
|线程池已为NotRunning且所有计数器归零 (WaitAll信号可能已被等待者消费) 时|IdleChecked (CAS), 若计数器归零则重新发布WaitAll信号, 随后回到NotRunning|直接跳过||
|尝试入队任务, 且当前为NotRunning状态时|Running (CAS)|直接跳过||

### CanCreateNewWorker

|触发事件|状态变化|如果CAS失败|前置依赖|
|----|----|----|----|
|准备创建线程时|NotAllowed (CAS)|直接跳过||
|创建线程完成时|Allowed|||

### CanDeleteRedundantWorker

|触发事件|状态变化|如果CAS失败|前置依赖|
|----|----|----|----|
|准备销毁线程时|NotAllowed (CAS)|直接跳过||
|销毁线程完成时|Allowed|||
|二次确认不需要销毁线程时|Allowed|||

## Worker状态机
|状态机|说明|值|
|----|----|----|
|WorkerState|Worker的运行状态|Idle (Default), Running, ToBeDisposed|
|CanDispose|用于防止多次Dispose|Allowed (Default), NotAllowed|
|CanForceStop|用于防止多次ForceStop|Allowed (Default), NotAllowed|
|CanGetWork|表示该Worker是否能够接受新Work|Allowed, NotAllowed (Default), ToBeDisabled, Disabled|
|WorkStealability|表示该Worker是否能够被任务窃取|Allowed (Default), NotAllowed|
|WorkHeldState|表示是否强制保持持有当前Work|NotHeld (Default), Held|

### WorkerState

|触发事件|状态变化|如果CAS失败|前置依赖|
|----|----|----|----|
|当入队新任务时|Running (CAS)|CAS用作先前状态判断, 失败无影响. 若CAS前为Idle则初始化, 否则仅入队或放入DAC Inbox.||
|当需要自然销毁线程时|ToBeDisposed (CAS)|恢复CanGetWork状态并跳过|CanGetWork=Disabled|
|当线程数量超限需要销毁线程时|ToBeDisposed||CanDeleteRedundantWorker=NotAllowed<br>&<br>CanGetWork=Disabled<br>&<br>WorkStealability=NotAllowed|
|当真正进入Idle状态时|Idle||CanGetWork=ToBeDisabled|
|当创建帮助执行的临时Worker时|Running|||
|当结束帮助执行的临时Worker时|Idle|||
|当开始强制停止时|ToBeDisposed (从Idle CAS)|中断时Worker为Running则不改变状态, 直接移除 (由运行中Worker计数记账)||

### CanDispose

|触发事件|状态变化|如果CAS失败|前置依赖|
|----|----|----|----|
|Dispose时|NotAllowed (CAS)|直接跳过||

### CanForceStop

|触发事件|状态变化|如果CAS失败|前置依赖|
|----|----|----|----|
|当准备强制停止时|NotAllowed (CAS)|直接跳过, 若关联返回值则返回代表强制停止失败的返回值||
|强制停止时若WorkerState已经处于非Running状态时|Allowed|||

### CanGetWork

|触发事件|状态变化|如果CAS失败|前置依赖|
|----|----|----|----|
|当Worker由于数量不足而被新建时|Allowed|||
|当Worker被尝试从Idle状态唤醒时|NotAllowed (CAS)|跳过并将其放回空闲队列, 但若该Worker已为Disabled则丢弃不再入队||
|当Worker被处于运行中并被尝试获取以入队新任务时|NotAllowed (CAS)|直接跳过||
|当找到比当前Worker更适合入队新任务的Worker时|Allowed|||
|当调度异步continuation时, 尝试认领先前执行该Work的Worker以使continuation在其本地执行|NotAllowed (CAS)|直接跳过, 改由线程池全局调度入队该continuation||
|认领的Worker用于异步continuation但其已不再Running时|Allowed (释放认领)|||
|当强制停止时|Disabled|||
|当Worker数量超限而被尝试销毁时|Disabled (CAS)|直接跳过|CanDeleteRedundantWorker=NotAllowed|
|二次确认不需要销毁线程时|Allowed|||
|当新任务被入队完成时 (窃取除外)|Allowed|||
|当尝试进入Idle状态时|ToBeDisabled (CAS)|直接跳过||
|当尝试进入Idle状态但在这段时间窗口中获取到了新任务时|Allowed (CAS)|CAS仅作为开发时验证||
|当尝试进入Idle状态成功且保活时间为零时|Disabled (CAS)|CAS仅作为开发时验证||
|当Worker因保活时间为零而即将被销毁, 但重派了排空到的等待中Work时|Allowed (CAS)|CAS仅作为开发时验证||
|当尝试进入Idle状态成功, 在被放入空闲Worker队列前 (等待唤醒或保活超时销毁), 或重派了排空到的等待中Work后|Allowed (CAS)|CAS仅作为开发时验证||
|当需要自然销毁线程时|Disabled (CAS)|使用自旋, 必定在成功或已经为Disabled状态 (失败但满足状态要求) 时退出自旋||
|当自然销毁线程失败 (出于竞态, 当前Worker已经恢复了运行) 时|Allowed (CAS)|CAS仅作为开发时验证||

### WorkStealability

|触发事件|状态变化|如果CAS失败|前置依赖|
|----|----|----|----|
|在帮助执行逻辑中被获取以窃取任务时|NotAllowed (CAS)|直接跳过||
|在帮助执行逻辑中被获取以窃取任务完成时|Allowed|||
|在工作窃取逻辑中被获取以窃取任务时|NotAllowed (CAS)|直接跳过||
|在工作窃取逻辑中找到等待中Work更多 (更适合窃取) 的Worker时|Allowed (释放先前认领的Worker)|||
|在被工作窃取且成功被窃取时|Allowed|||
|当需要冻结Worker与其当前持有的Work的关系 (强制停止或取消时) 时|NotAllowed (CAS)|使用自旋直到状态改变. 强制停止与取消均为非阻塞操作, 冻结一定会立即结束, 因此自旋一定是短自旋.||
|当需要解冻Worker与其当前持有的Work的关系时|Allowed|||
|当Worker数量超限而被尝试销毁时|NotAllowed (CAS)|恢复已获取的标志并跳过|CanDeleteRedundantWorker=NotAllowed&&CanGetWork=Disabled|

### WorkHeldState

|触发事件|状态变化|如果CAS失败|前置依赖|
|----|----|----|----|
|当需要冻结Worker与其当前持有的Work的关系 (强制停止或取消时) 时|Held (CAS)|使用自旋直到状态改变. 强制停止与取消均为非阻塞操作, 冻结一定会立即结束, 因此自旋一定是短自旋.|WorkStealability=NotAllowed|
|当需要解冻Worker与其当前持有的Work的关系时|NotHeld|||