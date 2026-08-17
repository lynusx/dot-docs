---
title: RenderMetaData
slug: RenderMetaData-class
---

在渲染树中保存不透明的元数据。

适用于用信息装饰渲染树，供之后使用。例如，可以在渲染树中存储一些信息，这些信息会在用户与渲染树交互时用到，但在交互发生之前不会产生任何视觉影响。

## 构造函数

### new

```dart
RenderMetaData({
  dynamic metaData,
  HitTestBehavior behavior,
  RenderBox? child,
})
```

创建一个保存不透明元数据的渲染对象。

[behavior] 参数默认为 [HitTestBehavior.deferToChild]。

## 实例属性

### metaData

渲染树会忽略的不透明元数据。
