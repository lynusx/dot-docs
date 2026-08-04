---
title: RootElement
slug: RootElement-class
---

The root of the element tree.

This element class is the instantiation of a [RootWidget]. It can be used only as the root of an [Element] tree (it cannot be mounted into another [Element]; its parent must be null).

In typical usage, it will be instantiated for a [RootWidget] by calling [RootWidget.attach]. In this usage, it is normally instantiated by the bootstrapping logic in the [WidgetsFlutterBinding] singleton created by [runApp].

## 构造函数

### new

```dart
RootElement(Widget widget)
```

Creates a [RootElement] for the provided [RootWidget].

