---
title: AnimatedIconData
slug: AnimatedIconData-class
---

Vector graphics data for icons used by [AnimatedIcon].

Instances of this class are currently opaque because we have not committed to a specific animated vector graphics format.

See also:

- [AnimatedIcons], a class that contains constants that implement this interface.

## 构造函数

### new

```dart
const AnimatedIconData()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### matchTextDirection

no setter
Whether this icon should be mirrored horizontally when text direction is right-to-left.

See also:

- [TextDirection], which discusses concerns regarding reading direction in Flutter.
- [Directionality], a widget which determines the ambient directionality.
