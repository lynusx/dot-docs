---
title: RenderSliverSemanticsAnnotations
slug: RenderSliverSemanticsAnnotations-class
---

为此子树的 [SemanticsNode] 添加注解。

## 构造函数

### new

```dart
RenderSliverSemanticsAnnotations({
  RenderSliver? child,
  required SemanticsProperties properties,
  bool container = false,
  bool explicitChildNodes = false,
  bool excludeSemantics = false,
  bool blockUserActions = false,
  Locale? localeForSubtree,
  TextDirection? textDirection,
})
```

创建一个附加语义注解的渲染对象。

如果 [SemanticsProperties.attributedLabel] 不为 null，则 [textDirection] 也不能为 null。
