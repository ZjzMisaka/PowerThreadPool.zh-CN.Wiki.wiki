回调功能允许使用QueueWorkItem或WorkOption的参数为任务设置回调. 默认回调可以使用 `PowerPoolOption.DefaultCallback`.  
回调返回一个 `ExecuteResult<TResult>` 对象, 对象持有以下属性:

### properties
**ID**: 任务ID.  
**Result**: 任务结果.  
**Status**: 表示任务的执行成功或者失败.  
**Exception**: 如果任务执行失败, 则此属性会包含关联的异常.  
**QueueDateTime**: 排队时间.  
**StartDateTime**: 开始时间.  
**EndDateTime**: 结束时间.  
**RetryInfo**: 重试信息.  

### 示例
**任务回调**
```csharp
powerPool.QueueWorkItem(() =>
{
    return 100;
}, (res) =>
{
    string id = res.ID;
    int result = res.Result;
    Exception exception = res.Exception;
    Status status = res.Status;
    // Do something
});
```

**默认回调**
```csharp
powerPool.PowerPoolOption = new PowerPoolOption()
{
    DefaultCallback = (res) =>
    {
        // Do something
    },
};
```