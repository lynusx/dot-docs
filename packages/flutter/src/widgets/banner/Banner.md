---
title: Banner
slug: Banner-class
---

在另一个组件的角落上方显示一条对角线消息。

适用于展示应用的执行模式（例如断言已启用）。

另请参阅：

- [CheckedModeBanner]，[WidgetsApp] 组件在调试模式下默认包含它，用于显示一条写着 “DEBUG” 的横幅。

## 构造函数

### new

```dart
const Banner({
  Key? key,
  Widget? child,
  required String message,
  TextDirection? textDirection,
  required BannerLocation location,
  TextDirection? layoutDirection,
  Color color = _kColor,
  TextStyle textStyle = _kTextStyle,
  BoxShadow shadow = _kShadow,
})
```

创建一个横幅（banner）。

## 实例属性

### child

要显示在横幅背后的组件。

{@macro flutter.widgets.ProxyWidget.child}

### color

横幅的颜色。

### layoutDirection

布局的方向性。

用于解析 [location] 的取值。

默认使用周边环境的 [Directionality]（如果存在的话）。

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

用于消除双向文本渲染方式的歧义。例如，如果消息是一段英文短语后接一段希伯来语短语，在 [TextDirection.ltr] 上下文中，英文短语会在左侧、希伯来语短语在其右侧；而在 [TextDirection.rtl] 上下文中，英文短语会在右侧、希伯来语短语在其左侧。

默认使用周边环境的 [Directionality]（如果存在的话）。

另请参阅：

- [layoutDirection]，控制 [location] 的解读方式。

### textStyle

横幅上显示文本的样式。
