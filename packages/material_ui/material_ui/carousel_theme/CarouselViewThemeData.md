---
title: CarouselViewThemeData
slug: CarouselViewThemeData-class
---

定义后代 [CarouselView] 组件的默认属性值。

后代组件通过 [CarouselViewTheme.of] 获取当前的 [CarouselViewThemeData] 对象。可以使用 [CarouselViewThemeData.copyWith] 自定义 [CarouselViewThemeData] 实例。

通常，[CarouselViewThemeData] 是通过 [ThemeData.carouselViewTheme] 作为整体 [Theme] 的一部分来指定的。

[CarouselViewThemeData] 的所有属性默认均为 `null`。为 null 时，[CarouselView] 会提供自己的默认值。

另请参阅：

- [CarouselViewTheme]，一个将主题传播给其后代的 [InheritedWidget]。
- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const CarouselViewThemeData({
  double? elevation,
  Color? backgroundColor,
  WidgetStateProperty<Color?>? overlayColor,
  OutlinedBorder? shape,
  EdgeInsets? padding,
  Clip? itemClipBehavior,
})
```

创建一个可用于 [ThemeData.carouselViewTheme] 的主题。

## 静态方法

### lerp

```dart
CarouselViewThemeData lerp(
  CarouselViewThemeData? a,
  CarouselViewThemeData? b,
  double t,
)
```

在两个轮播图主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

每个轮播图项的背景色。

覆盖 [CarouselView.backgroundColor] 的默认值。

### elevation

每个轮播图项的 z 坐标。

它控制轮播图下方阴影的大小。

覆盖 [CarouselView.elevation] 的默认值。

### itemClipBehavior

每个轮播图项的裁剪行为。

项目内容会根据此选项被裁剪（或不裁剪）。有关不同裁剪选项的更多详情，请参阅 [Clip] 枚举。

覆盖 [CarouselView.itemClipBehavior] 的默认值。

### overlayColor

用于表示轮播图项处于按下、悬停或聚焦状态的高亮颜色。

覆盖 [CarouselView.overlayColor] 的默认值。

### padding

围绕每个轮播图项的空白间距量。

覆盖 [CarouselView.padding] 的默认值。

### shape

轮播图项的 [Material] 的形状。

覆盖 [CarouselView.shape] 的默认值。

## 实例方法

### copyWith

```dart
CarouselViewThemeData copyWith({
  Color? backgroundColor,
  double? elevation,
  OutlinedBorder? shape,
  WidgetStateProperty<Color?>? overlayColor,
  EdgeInsets? padding,
  Clip? itemClipBehavior,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
</content>
