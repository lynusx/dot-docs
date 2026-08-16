---
title: ListWheelElement
slug: ListWheelElement-class
---

支持为 [ListWheelViewport] 惰性构建子项的 Element。

## 构造函数

### new

```dart
ListWheelElement(Widget widget)
```

创建一个为给定组件惰性构建子项的 Element。

## 实例方法

### retrieveWidget

```dart
Widget? retrieveWidget(int index)
```

向底层委托请求给定索引处的组件。

通常 builder 对每个索引只会被调用一次，结果会被缓存。但当该 element 被重建时，缓存会被清空。
