---
title: PopupMenuItemSelected
slug: PopupMenuItemSelected-typedef
---

```dart
typedef PopupMenuItemSelected<T> = void Function(T value)
```

选中某个菜单项时调用该回调的函数签名。参数为导致菜单关闭的 [PopupMenuItem] 的值。

由 [PopupMenuButton.onSelected] 使用。
