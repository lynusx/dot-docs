---
title: ComponentElement
slug: ComponentElement-class
---

An [Element] that composes other [Element]s.

Rather than creating a [RenderObject] directly, a [ComponentElement] creates [RenderObject]s indirectly by creating other [Element]s.

Contrast with [RenderObjectElement].

## 构造函数

### new

```dart
ComponentElement(Widget widget)
```

Creates an element that uses the given widget as its configuration.

## 实例方法

### build

```dart
Widget build()
```

Subclasses should override this function to actually call the appropriate `build` function (e.g., [StatelessWidget.build] or [State.build]) for their widget.

### performRebuild

```dart
void performRebuild()
```

override
Calls the [StatelessWidget.build] method of the [StatelessWidget] object (for stateless widgets) or the [State.build] method of the [State] object (for stateful widgets) and then updates the widget tree.

Called automatically during [mount] to generate the first build, and by [rebuild] when the element needs updating.

