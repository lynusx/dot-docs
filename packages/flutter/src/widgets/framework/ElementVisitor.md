---
title: ElementVisitor
slug: ElementVisitor-typedef
---

```dart
typedef ElementVisitor = void Function(Element element)
```

[BuildContext.visitChildElements] 回调的函数签名。

参数是正在被访问的子元素。

在此回调中可重入地调用 `element.visitChildElements` 是安全的。
