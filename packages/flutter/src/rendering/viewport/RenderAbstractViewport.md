---
title: RenderAbstractViewport
slug: RenderAbstractViewport-class
---

一个用于渲染对象的接口，这类渲染对象的内部尺寸大于外部尺寸。

有些渲染对象（如 [RenderViewport]）只展示其内容的一部分，这部分内容可通过 [ViewportOffset] 控制。此接口让框架能够识别这类渲染对象并与之交互，而无需了解各种视口的具体类型。

## 静态属性

### defaultCacheExtent

视口缓存范围的默认值。

此默认值假定使用 [CacheExtentStyle.pixel]。

另请参阅：

- [RenderViewportBase.cacheExtent]，了解缓存范围的定义。

## 静态方法

### maybeOf

```dart
RenderAbstractViewport? maybeOf(RenderObject? object)
```

返回最紧密包裹给定渲染对象的 [RenderAbstractViewport]。

如果该对象没有 [RenderAbstractViewport] 类型的祖先，此函数返回 null。

另请参阅：

- [RenderAbstractViewport.of]，与此方法类似，但在找不到 [RenderAbstractViewport] 祖先时会触发断言。

### of

```dart
RenderAbstractViewport of(RenderObject? object)
```

返回最紧密包裹给定渲染对象的 [RenderAbstractViewport]。

如果该对象没有 [RenderAbstractViewport] 类型的祖先，此函数在调试模式下会触发断言，在发布模式下会抛出异常。

另请参阅：

- [RenderAbstractViewport.maybeOf]，与此方法类似，但在找不到 [RenderAbstractViewport] 祖先时返回 null。

## 实例方法

### getOffsetToReveal

```dart
RevealedOffset getOffsetToReveal(
  RenderObject target,
  double alignment, {
  Rect? rect,
  Axis? axis,
})
```

返回显示 `target` [RenderObject] 所需的偏移量。

此方法被 [RenderViewportBase.showInViewport] 使用，而后者又被 [RenderViewportBase] 的 [RenderObject.showOnScreen] 使用，最终由无障碍系统用于实现辅助工具的滚动功能。

可选参数 `rect` 描述了应在视口中显示 `target` 对象的哪个区域。如果 `rect` 为 null，则会显示整个 `target` [RenderObject]（由其 [RenderObject.paintBounds] 定义）。如果提供了 `rect`，则必须以 `target` 对象的坐标系给出。

`alignment` 参数描述了应用返回的偏移量后目标应处的位置。如果 `alignment` 为 0.0，则子组件必须尽可能靠近视口的前缘。如果 `alignment` 为 1.0，则子组件必须尽可能靠近视口的后缘。如果 `alignment` 为 0.5，则子组件必须尽可能靠近视口的中心。

`target` 可能不是此视口的直接子组件，但必须是该视口的后代。此视口与 `target` 之间的其他视口不会被调整。

此方法假定视口的内容按线性方式移动，即当视口的偏移量变化 x 时，`target` 在视口内也会移动 x。

可选的 [Axis] 参数被 [RenderTwoDimensionalViewport.getOffsetToReveal] 用于确定应为哪个轴计算偏移量。一维子类（如 [RenderViewportBase] 和 [RenderListWheelViewport]）即使提供了 `axis` 值也会忽略它，因为它们只有一个 [Axis]。

在 [RenderTwoDimensionalViewport] 上调用此方法时，如果省略了 `axis`，则使用 [RenderTwoDimensionalViewport.mainAxis]。要在两个轴上都正确显示一个对象，应对每个 [Axis] 分别调用此方法，因为返回的 [RevealedOffset.offset] 只代表两个 [ScrollPosition] 中一个的偏移量。

另请参阅：

- [RevealedOffset]，描述此方法的返回值。
