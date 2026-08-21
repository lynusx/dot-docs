---
title: InkFeature
slug: InkFeature-class
---

[Material] 上的一种视觉反应。

要为 [Material] 添加水波纹效果，请通过 [Material.of] 获取 [MaterialInkController]，然后调用 [MaterialInkController.addInkFeature]。

## 构造函数

### new

```dart
InkFeature({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  VoidCallback? onRemoved,
})
```

为子类初始化字段。

## 实例属性

### controller

no setter
与此 [InkFeature] 关联的 [MaterialInkController]。

子类通常在需要重绘时用它调用 [MaterialInkController.markNeedsPaint]。

### onRemoved

当此水波纹效果在 Material 上不再可见时调用。

### referenceBox

该渲染框的可视位置定义了此水波纹效果的参照系。

## 实例方法

### dispose

```dart
void dispose()
```

释放与此水波纹效果关联的资源。

### paintFeature

```dart
void paintFeature(Canvas canvas, Matrix4 transform)
```

重写此方法以绘制水波纹效果。

transform 参数给出从画布坐标系到 [referenceBox] 坐标系的坐标转换。
