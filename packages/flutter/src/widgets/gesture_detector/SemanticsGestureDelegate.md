---
title: SemanticsGestureDelegate
slug: SemanticsGestureDelegate-class
---

A base class that describes what semantics notations a [RawGestureDetector] should add to the render object [RenderSemanticsGestureHandler].

It is used to allow custom [GestureDetector]s to add semantics notations.

## 构造函数

### new

```dart
const SemanticsGestureDelegate()
```

Create a delegate of gesture semantics.

## 实例方法

### assignSemantics

```dart
void assignSemantics(RenderSemanticsGestureHandler renderObject)
```

Assigns semantics notations to the [RenderSemanticsGestureHandler] render object of the gesture detector.

This method is called when the widget is created, updated, or during [RawGestureDetectorState.replaceGestureRecognizers].

