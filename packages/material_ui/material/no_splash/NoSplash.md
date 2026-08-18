---
title: NoSplash
slug: NoSplash-class
---

An [InteractiveInkFeature] that doesn't paint a splash.

Use [NoSplash.splashFactory] to defeat the default ink splash drawn by an [InkWell] or [ButtonStyle]. For example, to create an [ElevatedButton] that does not draw the default "ripple" ink splash when it's tapped:

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(
    splashFactory: NoSplash.splashFactory,
  ),
  onPressed: () { },
  child: const Text('No Splash'),
)
```

## 构造函数

### new

```dart
NoSplash({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required Color color,
  VoidCallback? onRemoved,
})
```

Create an [InteractiveInkFeature] that doesn't paint a splash.

## 静态属性

### splashFactory

Used to specify this type of ink splash for an [InkWell], [InkResponse] material [Theme], or [ButtonStyle].
