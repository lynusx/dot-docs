---
title: SemanticsTag
slug: SemanticsTag-class
---

[SemanticsNode] 的标签。

[SemanticsNode] 的父节点可以解读标签，并根据标签的存在与否，决定如何将被打标签的节点添加为子节点。标签不会被发送到引擎。

例如，[RenderSemanticsGestureHandler] 使用标签来判断某个子节点在语义上是否应从可滚动区域中排除。

所提供的 [name] 仅用于调试。使用相同的 [name] 和 `new` 运算符创建的两个标签不会被视为相同；而使用相同的 [name] 和 `const` 运算符创建的两个标签则始终相同。

## 构造函数

### new

```dart
const SemanticsTag(String name)
```

创建一个 [SemanticsTag]。

所提供的 [name] 仅用于调试。使用相同的 [name] 和 `new` 运算符创建的两个标签不会被视为相同；而使用相同的 [name] 和 `const` 运算符创建的两个标签则始终相同。

## 实例属性

### name
用于调试的、人类可读的标签名称。

该字符串不用于判断两个标签是否相同。

