---
title: IOSSystemContextMenuItemDataCustom
slug: IOSSystemContextMenuItemDataCustom-class
---

用于开发者自定义操作按钮的 [IOSSystemContextMenuItemData]。

必须指定 [title] 和 [onPressed]。

仅在 iOS 16.0 及以上版本支持。

另请参阅：

- [SystemContextMenuController]，用于显示系统上下文菜单。
- [IOSSystemContextMenuItemCustom]，在组件层面发挥类似的作用。

## 构造函数

### new

```dart
const IOSSystemContextMenuItemDataCustom({
  required String title,
  required VoidCallback onPressed,
})
```

创建一个 [IOSSystemContextMenuItemDataCustom] 实例。

## 实例属性

### callbackId

no setter
此自定义操作的唯一标识符。

### onPressed

选中该菜单项时执行的回调。
