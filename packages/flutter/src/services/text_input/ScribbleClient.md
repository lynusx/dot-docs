---
title: ScribbleClient
slug: ScribbleClient-class
---

An interface into iOS's stylus handwriting text input.

See also:

- [Scribe], which provides similar functionality for Android.
- [UIIndirectScribbleInteraction](https://developer.apple.com/documentation/uikit/uiindirectscribbleinteraction), which is iOS's API for Scribble.

## 实例属性

### bounds
no setter
The current bounds of the [ScribbleClient].

### elementIdentifier
no setter
A unique identifier for this element.

## 实例方法

### isInScribbleRect

```dart
bool isInScribbleRect(Rect rect)
```

Tests whether the [ScribbleClient] overlaps the given rectangle bounds.

### onScribbleFocus

```dart
void onScribbleFocus(Offset offset)
```

Called by the engine when the [ScribbleClient] should receive focus.

For example, this method is called during a UIIndirectScribbleInteraction.

