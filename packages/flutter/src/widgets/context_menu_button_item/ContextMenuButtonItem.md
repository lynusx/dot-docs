---
title: ContextMenuButtonItem
slug: ContextMenuButtonItem-class
---

上下文菜单按钮的类型和回调。

另请参阅：

- [AdaptiveTextSelectionToolbar]，可以接收一个 ContextMenuButtonItem 列表，并创建一个包含指定按钮的、平台特定的上下文菜单。
- [IOSSystemContextMenuItem]，作用类似，但用于 iOS 上由系统绘制的上下文菜单条目。

## 构造函数

### new

```dart
const ContextMenuButtonItem({
  required VoidCallback? onPressed,
  ContextMenuButtonType type = ContextMenuButtonType.custom,
  String? label,
})
```

创建一个 [ContextMenuButtonItem] 的 const 实例。

## 实例属性

### label

按钮上要显示的标签。

如果给定的 [type] 不是 [ContextMenuButtonType.custom]，且没有提供 label，则会查找该类型在当前平台上的默认标签。

### onPressed

按钮被按下时要调用的回调。

### type

该按钮所代表的类型。

## 实例方法

### copyWith

```dart
ContextMenuButtonItem copyWith({
  VoidCallback? onPressed,
  ContextMenuButtonType? type,
  String? label,
})
```

创建一个新的 [ContextMenuButtonItem]，并覆盖所提供的参数。
