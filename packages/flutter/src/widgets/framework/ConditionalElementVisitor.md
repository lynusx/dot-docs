---
title: ConditionalElementVisitor
slug: ConditionalElementVisitor-typedef
---

```dart
typedef ConditionalElementVisitor = bool Function(Element element)
```

[BuildContext.visitAncestorElements] 回调的函数签名。

参数是正在被访问的祖先元素。

返回 false 可以停止遍历。
