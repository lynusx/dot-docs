---
title: MetaData
slug: MetaData-class
---

在渲染树中保存不透明的元数据。

适用于用后续会被消费的信息来装饰渲染树。例如，你可以在渲染树中存储一些信息，这些信息会在用户与渲染树交互时被使用，但在交互发生之前不会产生任何视觉影响。

## 构造函数

### new

```dart
const MetaData({
  Key? key,
  dynamic metaData,
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  Widget? child,
})
```

创建一个保存不透明元数据的组件。

[behavior] 参数默认为 [HitTestBehavior.deferToChild]。

## 实例属性

### behavior

在命中测试期间应如何表现。

### metaData

被渲染树忽略的不透明元数据。
