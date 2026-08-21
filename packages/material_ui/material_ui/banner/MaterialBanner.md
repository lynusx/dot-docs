---
title: MaterialBanner
slug: MaterialBanner-class
---

一个 Material Design 横幅（banner）。

横幅用于显示重要且简明的消息，并提供操作供用户处理（或关闭该横幅）。横幅必须通过用户操作才能关闭。

横幅应显示在屏幕顶部、顶部应用栏下方。它是持久且非模态的，用户可以随时忽略它，也可以随时与它交互。

<callout-box>

直接放入组件树中的横幅是静态的。

{@macro material_ui.dartpad_guide}

{@example /example/lib/banner/material_banner.0.dart#body}

</callout-box>

<callout-box>

MaterialBanner 也可以通过 [ScaffoldMessenger] 来呈现。下面这个示例使用 ScaffoldMessengerState.showMaterialBanner() 来显示 MaterialBanner。

{@macro material_ui.dartpad_guide}

{@example /example/lib/banner/material_banner.1.dart#body}

</callout-box>

如果 [actions] 只有一项，会显示在 [content] 旁边；否则，[actions] 会显示在 [content] 下方。可以使用 [forceActionsBelow] 覆盖此行为。

如果 [actions] 显示在 [content] 下方，它们会以一行的形式排列；如果空间不足以显示全部内容，则会改为按列排列。

[actions] 和 [content] 是必需参数。还可以提供一个可选的前置组件（通常是 [Image]）。可以提供 [contentTextStyle] 和 [backgroundColor] 来自定义横幅样式。

此组件与 widgets 库中的 [Banner] 组件没有关联。

## 构造函数

### new

```dart
const MaterialBanner({
  super.key,
  required Widget content,
  TextStyle? contentTextStyle,
  required List<Widget> actions,
  double? elevation,
  Widget? leading,
  Color? backgroundColor,
  Color? surfaceTintColor,
  Color? shadowColor,
  Color? dividerColor,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? margin,
  EdgeInsetsGeometry? leadingPadding,
  bool forceActionsBelow = false,
  OverflowBarAlignment overflowAlignment = OverflowBarAlignment.end,
  Animation<double>? animation,
  VoidCallback? onVisible,
  double minActionBarHeight = 52.0,
})
```

创建一个 [MaterialBanner]。

[actions] 列表的长度不能为空。[elevation] 必须为 null 或非负数。

## 静态方法

### createAnimationController

```dart
AnimationController createAnimationController({
  required TickerProvider vsync,
})
```

创建一个动画控制器，用于驱动 [MaterialBanner] 的进入和退出动画。

## 实例属性

### actions

显示在 [MaterialBanner] 底部或尾部一侧的操作集合。

通常是一组 [TextButton] 组件。

### animation

当 [ScaffoldMessenger] 呈现该 Material 横幅时，驱动其进入和退出动画的动画对象。

### backgroundColor

此 [MaterialBanner] 表面的颜色。

如果为 `null`，则使用 [MaterialBannerThemeData.backgroundColor]；如果该值也为 `null`，则使用 [ThemeData.colorScheme] 的 [ColorScheme.surfaceContainerLow]。

### content

[MaterialBanner] 的内容。

通常是一个 [Text] 组件。

### contentTextStyle

[MaterialBanner] 的 [content] 中文本的样式。

如果为 `null`，则使用 [MaterialBannerThemeData.contentTextStyle]；如果该值也为 `null`，则使用 [ThemeData.textTheme] 的 [TextTheme.bodyMedium]。

### dividerColor

分隔线的颜色。

如果此属性为 null，则使用环境中的 [MaterialBannerThemeData.dividerColor]；如果该值也为 null，则默认值为 [ColorScheme.surfaceVariant]。

### elevation

放置该 Material 横幅所在的 z 坐标。

它控制该 Material 横幅下方阴影的大小。

定义横幅的 [Material.elevation]。

如果此属性为 null，则使用环境中的 [MaterialBannerThemeData.elevation]；如果该值也为 null，则默认值为 0。如果 elevation 为 0，且通过 [ScaffoldMessenger] 使用时，[Scaffold] 的 body 会被 MaterialBanner 向下推移。

### forceActionsBelow

用于强制将 [actions] 放置在 [content] 下方的覆盖开关，无论 [actions] 有多少项都会生效。

如果为 true，则 [actions] 会放置在 [content] 下方；如果为 false，则当 [actions] 的长度为 1 时放置在 [content] 尾部一侧，大于 1 时放置在 [content] 下方。

默认值为 false。

### leading

[MaterialBanner] 的（可选）前置组件。

通常是一个 [Icon] 组件。

### leadingPadding

[leading] 组件的内边距量。

默认值为 `EdgeInsetsDirectional.only(end: 16.0)`。

### margin

围绕 [MaterialBanner] 的空白区域。

如果 [margin] 为 null，则在该横幅的 [elevation] 为 0 时默认值为 0，否则默认值为 10。

### minActionBarHeight

可选的操作栏最小高度。

默认值为 52.0。

### onVisible

当 [ScaffoldMessenger] 呈现该 Material 横幅、且横幅首次在 [Scaffold] 内可见时调用。

### overflowAlignment

当 [actions] 按列排列时的水平对齐方式。

默认值为 [OverflowBarAlignment.end]。

### padding

[content] 的内边距量。

如果 [actions] 位于 [content] 下方，默认值为 `EdgeInsetsDirectional.only(start: 16.0, top: 24.0, end: 16.0, bottom: 4.0)`。

如果 [actions] 位于 [content] 尾部，默认值为 `EdgeInsetsDirectional.only(start: 16.0, top: 2.0)`。

### shadowColor

[MaterialBanner] 下方阴影的颜色。

如果此属性为 null，则使用环境中的 [MaterialBannerThemeData.shadowColor]；如果该值也为 null，则默认值为 null。

### surfaceTintColor

作为叠加层用于 [backgroundColor] 之上、以表示高度（elevation）的颜色。

如果为 null，则使用 [MaterialBannerThemeData.surfaceTintColor]；如果该值也为 null，则默认值为 [Colors.transparent]。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles)在其 [ColorScheme] 中引入了一套基于色调（tone）的表面和表面容器，提供了更高的灵活性。框架的意图是最终从中移除表面色调（surface tint color）。

## 实例方法

### withAnimation

```dart
MaterialBanner withAnimation(
  Animation<double> newAnimation, {
  Key? fallbackKey,
})
```

创建此 Material 横幅的一个副本，并将动画替换为给定的动画。

如果原始 Material 横幅没有 key，新创建的 Material 横幅将使用给定的后备 key。
</content>
