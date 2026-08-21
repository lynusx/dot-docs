---
title: InkHighlight
slug: InkHighlight-class
---

对 [Material] 中正在接收用户交互的部分施加的一种视觉强调效果。

此对象很少被直接创建。与其直接创建墨水高亮效果，不如考虑使用 [InkResponse] 或 [InkWell] 组件，它们会利用手势（如点击和长按）来触发墨水高亮效果。

另请参阅：

- [InkResponse]，利用手势在父级 [Material] 中触发墨水高亮和墨水飞溅效果。
- [InkWell]，一种矩形的 [InkResponse]（最常见的墨水响应类型）。
- [Material]，墨水高亮效果被绘制于其上的组件。
- [InkSplash]，一种墨水效果，用于展示对用户输入在 [Material] 上的反应。
- [Ink]，一个便捷组件，用于在 Material 组件上绘制图像和其他装饰。

## 构造函数

### new

```dart
InkHighlight({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required super.color,
  required TextDirection _textDirection,
  BoxShape _shape = BoxShape.rectangle,
  double? _radius,
  BorderRadius? borderRadius,
  super.customBorder,
  RectCallback? _rectCallback,
  VoidCallback? onRemoved,
  Duration fadeDuration = _kDefaultHighlightFadeDuration,
})
```

开始一个高亮动画。

[controller] 参数通常通过 `Material.of(context)` 获取。

如果给定了 `rectCallback`，它将提供高亮矩形区域；否则，高亮矩形区域与 [referenceBox] 重合。

高亮效果被移除时，将调用 `onRemoved`。

## 实例属性

### active

无设置器（setter）
表示该 material 的这部分是否正在被视觉强调。

## 实例方法

### activate

```dart
void activate()
```

开始对该 material 的这部分进行视觉强调。

### deactivate

```dart
void deactivate()
```

停止对该 material 的这部分进行视觉强调。
