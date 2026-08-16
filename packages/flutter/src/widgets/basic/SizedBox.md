---
title: SizedBox
slug: SizedBox-class
---

一个具有指定尺寸的盒子。

{@youtube 560 315 https://www.youtube.com/watch?v=EHPu_DzRfqA}

如果给定了子组件，该组件会在父组件约束允许的范围内，尽量让子组件的尺寸接近指定的 [height] 和 [width]。如果 width 或 height 为 null，该组件会尝试让自身在对应维度上与子组件的尺寸一致。如果子组件的尺寸依赖于其父组件的尺寸，则必须提供 height 和 width。

如果没有给定子组件，[SizedBox] 会在父组件约束允许的范围内，尽量让自身尺寸接近指定的 height 和 width。如果 [height] 或 [width] 为 null 或未指定，会被当作 0 处理。

可以使用 [SizedBox.expand] 构造函数创建一个 [SizedBox]，使其自身尺寸与父组件相匹配。这等价于将 [width] 和 [height] 都设为 [double.infinity]。

{@tool snippet}

在父组件约束允许的情况下，这段代码片段会让子组件（一个带有 [Text] 的 [Card]）拥有精确的 200x300 尺寸：

```dart
const SizedBox(
  width: 200.0,
  height: 300.0,
  child: Card(child: Text('Hello World!')),
)
```

{@end-tool}

## 故障排查

### 为什么我的 [SizedBox] 不生效？

在 Flutter 的布局协议中，约束（constraints）沿组件树向下传递，而尺寸（sizes）沿组件树向上传递。组件必须遵守其父组件传下来的约束。这可能导致 [SizedBox] 设置的值被忽略：

{@tool snippet}

这段代码片段让 [ColoredBox] 的尺寸变为 200x200。100x100 的尺寸设置被忽略了，因为它与父组件精确为 200x200 的约束不兼容：

```dart
const SizedBox(
  width: 200.0,
  height: 200.0,
  child: SizedBox( // Ignored!
    width: 100.0,
    height: 100.0,
    child: ColoredBox(color: Colors.green),
  ),
)
```

{@end-tool}

解决方法是把子组件 [SizedBox] 包裹在一个允许其尺寸在父组件尺寸范围内任意变化的组件中，比如 [Center] 或 [Align]。

另请参阅：

- [ConstrainedBox]，该类更通用的版本，接受任意的 [BoxConstraints] 而不是显式的宽度和高度。
- [UnconstrainedBox]，一个尝试让子组件不受约束进行绘制的容器。
- [FractionallySizedBox]，一个按可用空间的一部分来设置子组件尺寸的组件。
- [AspectRatio]，一个在父组件约束范围内、同时让子组件尺寸匹配给定宽高比的组件。
- [FittedBox]，根据给定的 [BoxFit] 规则来缩放和定位子组件以适配父组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。
- [理解约束](https://docs.flutter.dev/ui/layout/constraints)，一篇深入介绍 Flutter 布局的文章。

## 构造函数

### new

```dart
const SizedBox({Key? key, double? width, double? height, Widget? child})
```

创建一个固定尺寸的盒子。[width] 和 [height] 参数可以为 null，表示盒子的尺寸在对应维度上不受约束。

### expand

```dart
const SizedBox.expand({Key? key, Widget? child})
```

创建一个尺寸尽可能大（在父组件允许的范围内）的盒子。

### fromSize

```dart
SizedBox.fromSize({Key? key, Widget? child, Size? size})
```

创建一个具有指定尺寸的盒子。

### shrink

```dart
const SizedBox.shrink({Key? key, Widget? child})
```

创建一个尺寸尽可能小（在父组件允许的范围内）的盒子。

### square

```dart
const SizedBox.square({Key? key, Widget? child, double? dimension})
```

创建一个 [width] 和 [height] 相等的盒子。

## 实例属性

### height

如果非空，要求子组件的高度精确为此值。

### width

如果非空，要求子组件的宽度精确为此值。
