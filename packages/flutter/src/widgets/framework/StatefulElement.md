---
title: StatefulElement
slug: StatefulElement-class
---

An [Element] that uses a [StatefulWidget] as its configuration.

## 构造函数

### new

```dart
StatefulElement(StatefulWidget widget)
```

Creates an element that uses the given widget as its configuration.

## 实例属性

### state
no setter
The [State] instance associated with this location in the tree.

There is a one-to-one relationship between [State] objects and the [StatefulElement] objects that hold them. The [State] objects are created by [StatefulElement] in [mount].

