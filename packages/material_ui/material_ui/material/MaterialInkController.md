---
title: MaterialInkController
slug: MaterialInkController-class
---

一个接口，用于在 [Material] 上创建 [InkSplash] 和 [InkHighlight]。

通常通过 [Material.of] 获取。

## 实例属性

### color

no setter
Material 的颜色。

### vsync

no setter
此控制器所使用的 ticker provider。

通过 [addInkFeature] 添加到此控制器的水波纹效果，应使用此 vsync 来驱动其动画。

## 实例方法

### addInkFeature

```dart
void addInkFeature(InkFeature feature)
```

添加一个 [InkFeature]，例如 [InkSplash] 或 [InkHighlight]。

该水波纹效果会作为此控制器的一部分进行绘制。

### markNeedsPaint

```dart
void markNeedsPaint()
```

通知控制器，其中一个水波纹效果需要重绘。
