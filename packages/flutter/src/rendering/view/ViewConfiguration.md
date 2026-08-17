---
title: ViewConfiguration
slug: ViewConfiguration-class
---

根渲染对象的布局约束。

## 构造函数

### new

```dart
const ViewConfiguration({
  BoxConstraints physicalConstraints = const BoxConstraints(
    maxWidth: 0,
    maxHeight: 0,
  ),
  BoxConstraints logicalConstraints = const BoxConstraints(
    maxWidth: 0,
    maxHeight: 0,
  ),
  double devicePixelRatio = 1.0,
})
```

创建一个视图配置。

默认情况下，视图的 [logicalConstraints] 和 [physicalConstraints] 各维度都设为零（即该视图被强制设为 [Size.zero]），[devicePixelRatio] 为 1.0。

[ViewConfiguration.fromView] 是从给定 [ui.FlutterView] 推导 [ViewConfiguration] 更便捷的方式。

### fromView

```dart
ViewConfiguration.fromView(ui.FlutterView view)
```

为提供的 [ui.FlutterView] 创建一个视图配置。

## 实例属性

### devicePixelRatio

输出表面的像素密度。

### logicalConstraints

输出表面以逻辑像素表示的约束。

该约束会被传给根渲染对象的子级。

### physicalConstraints

输出表面以物理像素表示的约束。

在 [toPhysicalSize] 中，将根渲染对象的逻辑尺寸转换回供 [ui.FlutterView.render] 方法使用的物理像素时，会强制施加此约束。

## 实例方法

### shouldUpdateMatrix

```dart
bool shouldUpdateMatrix(ViewConfiguration oldConfiguration)
```

判断对于此配置，[toMatrix] 返回的值是否会与给定 `oldConfiguration` 对应的值不同。

### toMatrix

```dart
Matrix4 toMatrix()
```

创建一个应用了 [devicePixelRatio] 的变换矩阵。

该矩阵将点从应用的本地坐标系（以逻辑像素为单位）转换到 [ui.FlutterView] 的全局坐标系（以物理像素为单位）。

### toPhysicalSize

```dart
Size toPhysicalSize(Size logicalSize)
```

将以逻辑像素表示的给定 [Size] 转换为物理像素。

[ui.FlutterView.render] 方法只接受以物理像素表示的尺寸，但框架以逻辑像素运作。此方法用于将为 [RenderView] 计算出的逻辑尺寸转换回适合传给 [ui.FlutterView.render] 的物理尺寸。

默认情况下，此方法只是将给定的 [Size] 乘以 [devicePixelRatio]，并将结果约束在 [physicalConstraints] 范围内。
