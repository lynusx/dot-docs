---
title: InteractiveInkFeature
slug: InteractiveInkFeature-class
---

一个墨水特效，用于响应用户手势显示一个 [color] "水波纹"，该效果可被确认或取消。

当输入手势被识别时，子类会调用 [confirm]。例如，一次按下事件可能会触发一个墨水特效，并在检测到对应的抬起事件时确认该效果。

当输入手势在被识别前中止时，子类会调用 [cancel]。例如，一次按下事件可能会触发一个墨水特效，并在指针被拖出参考框时取消该效果。

[InkWell] 和 [InkResponse] 组件会生成此类的实例。

## 构造函数

### new

```dart
InteractiveInkFeature({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required Color _color,
  ShapeBorder? _customBorder,
  VoidCallback? onRemoved,
})
```

创建一个 InteractiveInkFeature。

## 实例属性

### color

无 setter
墨水的颜色。

### customBorder

无 setter
墨水可选的自定义边框。

## 实例方法

### cancel

```dart
void cancel()
```

当触发此特效出现的用户输入被取消时调用。

通常会使墨水逐渐消失。默认情况下此方法不执行任何操作。

### confirm

```dart
void confirm()
```

当触发此特效出现的用户输入被确认时调用。

通常会使墨水在材质上更快地扩散。默认情况下此方法不执行任何操作。

### paintInkCircle

```dart
void paintInkCircle({
  required Canvas canvas,
  required Matrix4 transform,
  required Paint paint,
  required Offset center,
  required double radius,
  TextDirection? textDirection,
  ShapeBorder? customBorder,
  BorderRadius borderRadius = BorderRadius.zero,
  RectCallback? clipCallback,
})
```

在传入的 [Canvas] 上绘制一个墨水水波纹或墨水涟漪。

[transform] 参数是 [Matrix4] 变换，通常用于将画布的坐标空间转换到墨水圆将要绘制的空间中。

[center] 是墨水圆圆心相对画布原点的 [Offset]。

[paint] 接受一个 [Paint] 对象，用于描述绘制墨水圆所用的样式，例如可以指定颜色、描边宽度、颜色滤镜等属性。

[radius] 是在画布上绘制的墨水圆的半径。

[clipCallback] 是用于获取裁剪墨水效果所需 [Rect] 的回调。如果 [clipCallback] 为 null，则不对墨水圆进行任何裁剪。

裁剪可以通过 3 种不同方式发生：1. 如果提供了 [customBorder]，则用它来确定裁剪路径。2. 如果 [customBorder] 为 null 且提供了 [borderRadius]，则画布会被一个由 [clipCallback] 和 [borderRadius] 生成的 [RRect] 裁剪。3. 如果 [borderRadius] 为默认值 [BorderRadius.zero]，则使用 [clipCallback] 提供的 [Rect] 进行裁剪。

如果 [customBorder] 非空，[textDirection] 会被它使用。这样一来，若 [customBorder] 的路径是用"起始"和"结束"而非"左"和"右"来表达的，也能正确定义其路径。

有关此函数用法的示例，请参阅 [InkSplash] 和 [InkRipple]。
