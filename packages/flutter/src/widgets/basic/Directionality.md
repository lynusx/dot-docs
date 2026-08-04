---
title: Directionality
slug: Directionality-class
---

A widget that determines the ambient directionality of text and text-direction-sensitive render objects.

For example, [Padding] depends on the [Directionality] to resolve [EdgeInsetsDirectional] objects into absolute [EdgeInsets] objects.

{@tool snippet}

This example uses a right-to-left [TextDirection] and draws a blue box with a right margin of 8 pixels.

```dart
Directionality(
  textDirection: TextDirection.rtl,
  child: Container(
    margin: const EdgeInsetsDirectional.only(start: 8),
    color: Colors.blue,
  ),
)
```
{@end-tool}

## 构造函数

### new

```dart
const Directionality({
  Key? key,
  required TextDirection textDirection,
  required Widget child,
})
```

Creates a widget that determines the directionality of text and text-direction-sensitive render objects.

## 静态方法

### maybeOf

```dart
TextDirection? maybeOf(BuildContext context)
```

The text direction from the closest instance of this class that encloses the given context.

If there is no [Directionality] ancestor widget in the tree at the given context, then this will return null.

Typical usage is as follows:

```dart
TextDirection? textDirection = Directionality.maybeOf(context);
```

See also:

- [of], which will throw if no [Directionality] ancestor widget is in the tree.

### of

```dart
TextDirection of(BuildContext context)
```

The text direction from the closest instance of this class that encloses the given context.

If there is no [Directionality] ancestor widget in the tree at the given context, then this will throw a descriptive [FlutterError] in debug mode and an exception in release mode.

Typical usage is as follows:

```dart
TextDirection textDirection = Directionality.of(context);
```

See also:

- [maybeOf], which will return null if no [Directionality] ancestor widget is in the tree.

## 实例属性

### textDirection
The text direction for this subtree.

