---
title: LeafRenderObjectWidget
slug: LeafRenderObjectWidget-class
---

为没有子元素的 [RenderObject] 子类进行配置的 [RenderObjectWidget] 的超类。

子类必须实现 [createRenderObject] 和 [updateRenderObject]。

## 构造函数

### new

```dart
const LeafRenderObjectWidget({Key? key})
```

抽象的 const 构造函数。这个构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。
