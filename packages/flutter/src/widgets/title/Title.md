---
title: Title
slug: Title-class
---

一个向操作系统描述该应用的组件。

## 构造函数

### new

```dart
Title({
  Key? key,
  String title = '',
  required Color color,
  required Widget child,
})
```

创建一个向 Android 操作系统描述该应用的组件。

如果未提供 [title]，默认值为空字符串。[color] 必须是一个不透明的颜色（即 color.alpha 必须为 255（0xFF））。[color] 和 [child] 都是必需的参数。

## 实例属性

### child

树中位于该组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### color

窗口管理器（window manager）用于标识该应用的颜色。必须是一个不透明的颜色（即 color.alpha 必须为 255（0xFF）），且不能为 null。

### title

该应用供窗口管理器使用的单行描述文字。
