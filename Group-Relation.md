### 组关系

组关系允许在组之间建立父子关系. 在对父组进行操作时, 这些操作也会包括其子组. 

### 设置组关系
要设置组关系, 使用 `SetGroupRelation` 函数. 此函数在两个组之间建立父子关系. 
```csharp
// 将 GroupB 设置为 GroupA 的子组
powerPool.SetGroupRelation("GroupA", "GroupB");
```

### 移除组关系
要移除组关系, 可使用 `RemoveGroupRelation` 函数. 此函数可以将特定子组从父组中移除, 或者移除父组的所有子组. 
```csharp
// 移除 GroupA 的所有子组
powerPool.RemoveGroupRelation("GroupA"); 
// 将 GroupB 从 GroupA 的子组中移除
powerPool.RemoveGroupRelation("GroupA", "GroupB"); 
```

### 重置组关系
要重置所有组关系, 使用 `ResetGroupRelation` 函数. 此函数移除组之间现有的所有父子关系. 
```csharp
// 清除所有组关系, 将结构重置为初始状态
powerPool.ResetGroupRelation();
```