---
title: TransformationController
slug: TransformationController-class
---

A thin wrapper on [ValueNotifier] whose value is a [Matrix4] representing a transformation.

The [value] defaults to the identity matrix, which corresponds to no transformation.

See also:

- [InteractiveViewer.transformationController] for detailed documentation on how to use TransformationController with [InteractiveViewer].

## 构造函数

### new

```dart
TransformationController([Matrix4? value])
```

Create an instance of [TransformationController].

The [value] defaults to the identity matrix, which corresponds to no transformation.

## 实例方法

### toScene

```dart
Offset toScene(Offset viewportPoint)
```

Return the scene point at the given viewport point.

A viewport point is relative to the parent while a scene point is relative to the child, regardless of transformation. Calling toScene with a viewport point essentially returns the scene coordinate that lies underneath the viewport point given the transform.

The viewport transforms as the inverse of the child (i.e. moving the child left is equivalent to moving the viewport right).

This method is often useful when determining where an event on the parent occurs on the child. This example shows how to determine where a tap on the parent occurred on the child.

```dart
@override
Widget build(BuildContext context) {
  return GestureDetector(
    onTapUp: (TapUpDetails details) {
      _childWasTappedAt = _transformationController.toScene(
        details.localPosition,
      );
    },
    child: InteractiveViewer(
      transformationController: _transformationController,
      child: child,
    ),
  );
}
```

