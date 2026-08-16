---
title: BannerPainter
slug: BannerPainter-class
---

绘制一个 [Banner]。

## 构造函数

### new

```dart
BannerPainter({
  required String message,
  required TextDirection textDirection,
  required BannerLocation location,
  required TextDirection layoutDirection,
  Color color = _kColor,
  TextStyle textStyle = _kTextStyle,
  BoxShadow shadow = _kShadow,
})
```

创建一个横幅绘制器（banner painter）。

## 实例属性

### color

绘制在 [message] 背后的颜色。

默认值为暗红色。

### layoutDirection

布局的方向性。

该值用于解读横幅的 [location]。

另请参阅：

- [textDirection]，控制 [message] 的阅读方向。

### location

在何处显示横幅（例如右上角）。

### message

横幅中要显示的消息。

### shadow

横幅的阴影属性。

使用 [BoxShadow] 对象定义阴影的颜色、模糊半径与扩散半径。这些属性可用于创建不同的阴影效果。

### textDirection

文本的方向性。

该值用于消除双向文本渲染方式的歧义。例如，如果消息是一段英文短语后接一段希伯来语短语，在 [TextDirection.ltr] 上下文中，英文短语会在左侧、希伯来语短语在其右侧；而在 [TextDirection.rtl] 上下文中，英文短语会在右侧、希伯来语短语在其左侧。

另请参阅：

- [layoutDirection]，控制 [location] 中取值的解读方式。

### textStyle

用于 [message] 的文本样式。

默认值为白色粗体文本。

## 实例方法

### dispose

```dart
void dispose()
```

释放该绘制器持有的资源。

调用此方法后，该对象将不再可用。
