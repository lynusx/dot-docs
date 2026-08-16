---
title: StatefulElement
slug: StatefulElement-class
---

以 [StatefulWidget] 作为其配置的 [Element]。

## 构造函数

### new

```dart
StatefulElement(StatefulWidget widget)
```

创建一个以给定组件作为其配置的元素。

## 实例属性

### state

无设置方法
与树中此位置关联的 [State] 实例。

[State] 对象与持有它们的 [StatefulElement] 对象之间是一一对应的关系。[State] 对象由 [StatefulElement] 在 [mount] 中创建。
