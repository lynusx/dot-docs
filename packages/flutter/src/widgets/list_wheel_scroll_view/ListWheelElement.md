---
title: ListWheelElement
slug: ListWheelElement-class
---

Element that supports building children lazily for [ListWheelViewport].

## 构造函数

### new

```dart
ListWheelElement(Widget widget)
```

Creates an element that lazily builds children for the given widget.

## 实例方法

### retrieveWidget

```dart
Widget? retrieveWidget(int index)
```

Asks the underlying delegate for a widget at the given index.

Normally the builder is only called once for each index and the result will be cached. However when the element is rebuilt, the cache will be cleared.

