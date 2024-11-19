If WorkOption.Dependents is set, the work will not start until all dependent works have completed execution.  

```csharp
string id0 = powerPool.QueueWorkItem(() =>
{
    //Do something
});
string id1 = powerPool.QueueWorkItem(() =>
{
    //Do something
});

powerPool.QueueWorkItem(() =>
{
    //Do something
},
new WorkOption()
{
    Dependents = new ConcurrentSet<string>() { id0, id1 }
});
```

The thread pool will only save the information of works that have failed, and the record of failed works will be cleared when the thread pool enters the Idle state and is restarted, unless the `PowerPoolOption.ClearFailedWorkRecordWhenPoolStart` is set to false.  
If a work begins execution when its dependent works may already be complete, normally, if the work it depends on fail to complete, then it should not be allowed to execute.  
If `PowerPoolOption.ClearFailedWorkRecordWhenPoolStart` is true, to prevent the loss of failure informations leading to the thread pool erroneously allowing the work to start, one can use [PowerPool.EnablePoolIdleCheck](https://github.com/ZjzMisaka/PowerThreadPool/wiki/PowerPool) to temporarily halt the thread pool's idle check until this work has been added to the thread pool.  