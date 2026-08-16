---
title: AnimatedRotation
slug: AnimatedRotation-class
---

[Transform.rotate] 的动画版本，只要给定的旋转角度发生变化，就会在给定的时长内自动过渡子组件的旋转。

{@tool snippet}

以下代码定义了一个组件，它使用 [AnimatedRotation]，每按一次按钮就将 [FlutterLogo] 逐渐旋转八分之一圈（45 度）。

```dart
class LogoRotate extends StatefulWidget {
  const LogoRotate({super.key});

  @override
  State<LogoRotate> createState() => LogoRotateState();
}

class LogoRotateState extends State<LogoRotate> {
  double turns = 0.0;

  void _changeRotation() {
    setState(() => turns += 1.0 / 8.0);
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: <Widget>[
        ElevatedButton(
          onPressed: _changeRotation,
          child: const Text('Rotate Logo'),
        ),
        Padding(
          padding: const EdgeInsets.all(50),
          child: AnimatedRotation(
            turns: turns,
            duration: const Duration(seconds: 1),
            child: const FlutterLogo(),
          ),
        ),
      ],
    );
  }
}
```

{@end-tool}

另请参阅：

- [AnimatedScale]，用于对子组件的缩放执行动画。
- [RotationTransition]，此组件的显式动画版本，由调用方提供 [Animation] 而非内置生成。

## 构造函数

### new

```dart
const AnimatedRotation({
  Key? key,
  Widget? child,
  required double turns,
  Alignment alignment = Alignment.center,
  FilterQuality? filterQuality,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式对其旋转执行动画的组件。

## 实例属性

### alignment

旋转所在坐标系原点相对于盒子大小的对齐方式。

例如，若要将旋转的原点设为底部中间，可以使用 (0.0, 1.0) 这个对齐方式。

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### filterQuality

以位图操作方式应用该变换时使用的过滤质量。

{@macro flutter.widgets.Transform.optional.FilterQuality}

### turns

控制子组件旋转的动画。

如果 turns 动画的当前值为 v，那么子组件在绘制前会被旋转 v * 2 * pi 弧度。
