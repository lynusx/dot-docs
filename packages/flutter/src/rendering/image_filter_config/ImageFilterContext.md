---
title: ImageFilterContext
slug: ImageFilterContext-class
---

解析 [ImageFilterConfig] 时提供的上下文信息。

另请参阅：

- [ImageFilterConfig.resolve]，接收此类的实例来创建 [ui.ImageFilter]。

## 构造函数

### new

```dart
const ImageFilterContext({required ui.Rect bounds})
```

创建一个 [ImageFilterContext]。

## 实例属性

### bounds

在本地坐标空间中应用滤镜的边界。

以画布当前坐标空间指定，并受当前变换的影响。在最终画布坐标系中，该边界可能并不与坐标轴对齐。

通常是应用该滤镜的组件或渲染对象的边界。
