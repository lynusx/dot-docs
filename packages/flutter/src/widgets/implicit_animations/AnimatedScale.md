---
title: AnimatedScale
slug: AnimatedScale-class
---

Animated version of [Transform.scale] which automatically transitions the child's scale over a given duration whenever the given scale changes.

{@tool snippet}

This code defines a widget that uses [AnimatedScale] to change the size of [FlutterLogo] gradually to a new scale whenever the button is pressed.

```dart
class LogoScale extends StatefulWidget {
  const LogoScale({super.key});

  @override
  State<LogoScale> createState() => LogoScaleState();
}

class LogoScaleState extends State<LogoScale> {
  double scale = 1.0;

  void _changeScale() {
    setState(() => scale = scale == 1.0 ? 3.0 : 1.0);
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: <Widget>[
        ElevatedButton(
          onPressed: _changeScale,
          child: const Text('Scale Logo'),
        ),
        Padding(
          padding: const EdgeInsets.all(50),
          child: AnimatedScale(
            scale: scale,
            duration: const Duration(seconds: 2),
            child: const FlutterLogo(),
          ),
        ),
      ],
    );
  }
}
```
{@end-tool}

See also:

- [AnimatedRotation], for animating the rotation of a child.
- [AnimatedSize], for animating the resize of a child based on changes in layout.
- [AnimatedSlide], for animating the translation of a child by a given offset relative to its size.
- [ScaleTransition], an explicitly animated version of this widget, where an [Animation] is provided by the caller instead of being built in.

## 构造函数

### new

```dart
const AnimatedScale({
  Key? key,
  Widget? child,
  required double scale,
  Alignment alignment = Alignment.center,
  FilterQuality? filterQuality,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

Creates a widget that animates its scale implicitly.

## 实例属性

### alignment
The alignment of the origin of the coordinate system in which the scale takes place, relative to the size of the box.

For example, to set the origin of the scale to bottom middle, you can use an alignment of (0.0, 1.0).

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### filterQuality
The filter quality with which to apply the transform as a bitmap operation.

{@macro flutter.widgets.Transform.optional.FilterQuality}

### scale
The target scale.

