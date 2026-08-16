---
title: SemanticsDebugger
slug: SemanticsDebugger-class
---

一个用于可视化子组件语义信息的组件。

该组件有助于了解应用是如何向辅助功能技术呈现自身的。

## 构造函数

### new

```dart
const SemanticsDebugger({
  Key? key,
  required Widget child,
  TextStyle labelStyle = const TextStyle(
    color: Color(0xFF000000),
    fontSize: 10.0,
    height: 0.8,
  ),
})
```

创建一个用于可视化子组件语义信息的组件。

[labelStyle] 决定了语义标签所使用的 [TextStyle]。

## 实例属性

### child

该组件在组件树中的下一级子组件。

{@macro flutter.widgets.ProxyWidget.child}

### labelStyle

渲染语义标签时使用的 [TextStyle]。
