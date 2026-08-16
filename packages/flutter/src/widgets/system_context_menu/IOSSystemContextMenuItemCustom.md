---
title: IOSSystemContextMenuItemCustom
slug: IOSSystemContextMenuItemCustom-class
---

为开发者自定义的操作按钮创建一个 [IOSSystemContextMenuItem] 实例。

仅在 iOS 16.0 及以上版本支持。

必须提供 [title] 和 [onPressed] 回调。

{@tool dartpad}
本示例展示了如何为 iOS 系统上下文菜单添加自定义菜单项。

** See code in examples/api/lib/widgets/system_context_menu/system_context_menu.1.dart **
{@end-tool}

另请参阅：

- [SystemContextMenu]，一个可用于显示系统上下文菜单的组件。
- [IOSSystemContextMenuItemDataCustom]，它为该按钮指定了要发送给平台的数据。

## 构造函数

### new

```dart
const IOSSystemContextMenuItemCustom({
  required String title,
  required VoidCallback onPressed,
})
```

创建一个 [IOSSystemContextMenuItemCustom] 实例。

## 实例属性

### onPressed

按钮被按下时调用的回调。
