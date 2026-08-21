---
title: RefreshProgressIndicator
slug: RefreshProgressIndicator-class
---

用于表示组件内容刷新进度的指示器。

通常用于下拉刷新交互。要查看由 [Scrollable] 组件驱动的下拉刷新的完整实现，请参阅 [RefreshIndicator]。

指示器圆弧通过 [valueColor]（一个动画值）显示。要指定恒定颜色，可使用：`AlwaysStoppedAnimation<Color>(color)`。

另请参阅：

- [RefreshIndicator]，当底层的垂直可滚动组件被过度滚动时，会自动显示一个 [CircularProgressIndicator]。

## 构造函数

### new

```dart
const RefreshProgressIndicator({
  super.key,
  double? value,
  Color? backgroundColor,
  Color? color,
  Animation<Color?>? valueColor,
  double? strokeWidth = defaultStrokeWidth,
  double? strokeAlign,
  String? semanticsLabel,
  String? semanticsValue,
  StrokeCap? strokeCap,
  double elevation = 2.0,
  EdgeInsetsGeometry indicatorMargin = const EdgeInsets.all(4.0),
  EdgeInsetsGeometry indicatorPadding = const EdgeInsets.all(12.0),
})
```

创建一个刷新进度指示器。

请勿直接创建刷新进度指示器，而应考虑将 [RefreshIndicator] 与 [Scrollable] 组件搭配使用。

{@macro material_ui.ProgressIndicator.ProgressIndicator}

## 静态属性

### defaultStrokeWidth

默认描边宽度。

## 实例属性

### backgroundColor

override
无设置器
{@template material_ui.RefreshProgressIndicator.backgroundColor}
填充刷新指示器下方圆形区域的背景颜色。

如果 [RefreshIndicator.backgroundColor] 为空，则使用环境中的 [ProgressIndicatorThemeData.refreshBackgroundColor]。如果该值也为空，则使用环境主题的 [ThemeData.canvasColor]。
{@endtemplate}

### elevation

{@macro material_ui.material.elevation}

### indicatorMargin

用于内缩整个指示器的间距大小，用以容纳该指示器的阴影高度（elevation）。

### indicatorPadding

用于内缩内部刷新指示器的间距大小。
