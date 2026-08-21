---
title: PopupMenuItemBuilder
slug: PopupMenuItemBuilder-typedef
---

```dart
typedef PopupMenuItemBuilder<T> =
    List<PopupMenuEntry<T>> Function(BuildContext context)
```

[PopupMenuButton] 用于在按钮被按下时惰性构建所显示菜单项的函数签名。

由 [PopupMenuButton.itemBuilder] 使用。
