---
title: LocalHistoryEntry
slug: LocalHistoryEntry-class
---

[LocalHistoryRoute] 历史记录中的一个条目。

[LocalHistoryEntry] 表示某个路由内部的"迷你"导航状态。它允许 widget 或 UI 组件在本地处理返回按钮或弹出（pop）操作,而不影响主导航器堆栈。

它通常用于对话框、底部弹出表单（bottom sheet）或可独立于所在路由关闭的行内可展开面板等 widget。

当移除某个本地历史记录条目时（例如通过返回按钮）,系统会先调用 [onRemove] 回调。只有在所有本地历史记录条目都被移除后,该路由本身才会被弹出。

{@tool sample}
这个示例演示了如何使用 [LocalHistoryEntry] 显示一个可以用返回按钮关闭的面板。

** See code in examples/api/lib/widgets/routes/local_history_entry.0.dart **
{@end-tool}

另请参阅：

- [LocalHistoryRoute],用于管理本地历史记录条目的堆栈。
- [ModalRoute.addLocalHistoryEntry],用于向路由添加一个条目。
- [showModalBottomSheet],它在内部使用本地历史记录条目来处理返回按钮行为。

## 构造函数

### new

```dart
LocalHistoryEntry({
  VoidCallback? onRemove,
  bool impliesAppBarDismissal = true,
})
```

创建 [LocalHistoryRoute] 历史记录中的一个条目。

如果未提供 [impliesAppBarDismissal],默认值为 true。

## 实例属性

### impliesAppBarDismissal

该条目所属路由中的 [AppBar] 是否应该自动添加返回按钮或关闭按钮。

默认值为 true。

### onRemove

当该条目从其关联的 [LocalHistoryRoute] 历史记录中移除时调用。

## 实例方法

### remove

```dart
void remove()
```

将该条目从其关联的 [LocalHistoryRoute] 历史记录中移除。
