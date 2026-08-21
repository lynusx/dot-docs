---
title: ButtonStyle
slug: ButtonStyle-class
---

大多数按钮共有的视觉属性。

按钮及其主题都有一个 ButtonStyle 属性，用于定义可覆盖默认值的视觉属性。默认值由各个按钮组件自行定义，通常基于整体主题的 [ThemeData.colorScheme] 和 [ThemeData.textTheme]。

ButtonStyle 的所有属性默认均为 null。

ButtonStyle 的许多属性都是 [WidgetStateProperty] 对象，会根据按钮的状态解析为不同的值。例如，[Color] 属性用 `WidgetStateProperty<Color>` 定义，可以根据按钮是否被按下、悬停、聚焦、禁用等状态解析为不同的颜色。

这些属性既可以只覆盖某一种状态的默认值，也可以覆盖所有状态的默认值。例如，要创建一个背景色为主题色方案主色、透明度为 50% 的 [ElevatedButton]，但仅在按钮被按下时生效，可以这样写：

```dart
ElevatedButton(
  style: ButtonStyle(
    backgroundColor: WidgetStateProperty.resolveWith<Color?>(
      (Set<WidgetState> states) {
        if (states.contains(WidgetState.pressed)) {
          return Theme.of(context).colorScheme.primary.withValues(alpha: 0.5);
        }
        return null; // 使用组件的默认值。
      },
    ),
  ),
  child: const Text('Fly me to the moon'),
  onPressed: () {
    // ...
  },
),
```

在这种情况下，其他所有按钮状态的背景色都会回退到 ElevatedButton 的默认值。要无条件地为所有状态设置按钮的 [backgroundColor]，可以这样写：

```dart
ElevatedButton(
  style: const ButtonStyle(
    backgroundColor: WidgetStatePropertyAll<Color>(Colors.green),
  ),
  child: const Text('Let me play among the stars'),
  onPressed: () {
    // ...
  },
),
```

直接配置 ButtonStyle 可以非常精确地控制按钮在所有状态下的视觉属性。当需要自定义的"品牌化"外观时，通常就需要这种程度的控制。不过在许多情况下，基于少量简单参数进行相对全面的调整会更实用。按钮的 styleFrom() 方法就能实现这种整体性的调整。例如可参阅：[ElevatedButton.styleFrom]、[FilledButton.styleFrom]、[OutlinedButton.styleFrom]、[TextButton.styleFrom]。

例如，要覆盖 [TextButton] 默认的文本和图标颜色以及叠加层颜色，并对按下、聚焦、悬停状态应用所有标准的透明度调整，可以这样写：

```dart
TextButton(
  style: TextButton.styleFrom(foregroundColor: Colors.green),
  child: const Text('Let me see what spring is like'),
  onPressed: () {
    // ...
  },
),
```

要以相同方式配置应用程序中的所有文本按钮，可以在整体主题中指定 `textButtonTheme`：

```dart
MaterialApp(
  theme: ThemeData(
    textButtonTheme: TextButtonThemeData(
      style: TextButton.styleFrom(foregroundColor: Colors.green),
    ),
  ),
  home: const MyAppHome(),
),
```

## Material 3 按钮类型

Material Design 3 规定了 5 种常见按钮类型。Flutter 通过以下按钮类提供对它们的支持：<style>table,td,th { border-collapse: collapse; padding: 0.45em; } td { border: 1px solid }</style>

| 类型 | Flutter 实现 | | :----------- | :---------------------- | | Elevated（提升） | [ElevatedButton] | | Filled（填充） | [FilledButton] | | Filled Tonal（色调填充） | [FilledButton.tonal] | | Outlined（轮廓） | [OutlinedButton] | | Text（文本） | [TextButton] |

<callout-box>

此示例展示了如何使用 Flutter 创建 Material 3 的每一种按钮类型。

{@macro material_ui.dartpad_guide}

{@example /example/lib/button_style/button_style.0.dart#body}

</callout-box>

另请参阅：

- [ElevatedButtonTheme]，[ElevatedButton] 的主题。
- [FilledButtonTheme]，[FilledButton] 的主题。
- [OutlinedButtonTheme]，[OutlinedButton] 的主题。
- [TextButtonTheme]，[TextButton] 的主题。

## 构造函数

### new

```dart
const ButtonStyle({
  WidgetStateProperty<TextStyle?>? textStyle,
  WidgetStateProperty<Color?>? backgroundColor,
  WidgetStateProperty<Color?>? foregroundColor,
  WidgetStateProperty<Color?>? overlayColor,
  WidgetStateProperty<Color?>? shadowColor,
  WidgetStateProperty<Color?>? surfaceTintColor,
  WidgetStateProperty<double?>? elevation,
  WidgetStateProperty<EdgeInsetsGeometry?>? padding,
  WidgetStateProperty<Size?>? minimumSize,
  WidgetStateProperty<Size?>? fixedSize,
  WidgetStateProperty<Size?>? maximumSize,
  WidgetStateProperty<Color?>? iconColor,
  WidgetStateProperty<double?>? iconSize,
  IconAlignment? iconAlignment,
  WidgetStateProperty<BorderSide?>? side,
  WidgetStateProperty<OutlinedBorder?>? shape,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? tapTargetSize,
  Duration? animationDuration,
  bool? enableFeedback,
  AlignmentGeometry? alignment,
  InteractiveInkFeatureFactory? splashFactory,
  ButtonLayerBuilder? backgroundBuilder,
  ButtonLayerBuilder? foregroundBuilder,
})
```

创建一个 [ButtonStyle]。

## 静态方法

### lerp

```dart
ButtonStyle? lerp(ButtonStyle? a, ButtonStyle? b, double t)
```

在两个 [ButtonStyle] 之间进行线性插值。

## 实例属性

### alignment

按钮子组件的对齐方式。

通常按钮的尺寸恰好足以容纳其子组件及内边距。如果按钮的尺寸被约束为固定大小（例如用 [SizedBox] 将其包裹），此属性定义子组件在可用空间内的对齐方式。

始终默认为 [Alignment.center]。

### animationDuration

定义 [shape] 和 [elevation] 变化动画的持续时间。

组件默认值通常为 [kThemeChangeDuration]。

### backgroundBuilder

创建一个组件，作为该按钮 [Material] 的子组件，其自身的子组件则是按钮的其余部分，包括按钮的 `child` 参数。

由 [backgroundBuilder] 创建的组件被约束为与整个按钮相同的大小，并显示在按钮子组件的后面。由 [foregroundBuilder] 创建的组件被约束为与按钮子组件相同的大小，即按照 [ButtonStyle.padding] 内缩，并按照按钮的 [ButtonStyle.alignment] 对齐。

默认情况下，返回的组件会按照 Material 的 [ButtonStyle.shape] 进行裁剪。

另请参阅：

- [foregroundBuilder]，用于创建一个与按钮子组件大小相同、且分层显示在子组件后面的组件。
- [ButtonStyleButton.clipBehavior]，了解更多关于配置裁剪的信息。

### backgroundColor

按钮的背景填充色。

### elevation

按钮 [Material] 的高度（elevation）。

### enableFeedback

检测到的手势是否应提供声音和/或触觉反馈。

例如，在 Android 上，启用反馈时，点击会产生咔嗒声，长按会产生短暂振动。

组件默认值通常为 true。

另请参阅：

- [Feedback]，用于为特定操作提供平台专属的反馈。

### fixedSize

按钮的尺寸。

此尺寸仍受该样式的 [minimumSize] 和 [maximumSize] 约束。值为 [double.infinity] 的固定尺寸维度会被忽略。

按钮所处矩形区域的大小可能会因 [tapTargetSize] 而更大。

要指定固定宽度、默认高度的按钮，使用 `fixedSize: Size.fromWidth(320)`；同理，要指定固定高度、默认宽度，使用 `fixedSize: Size.fromHeight(100)`。

### foregroundBuilder

创建一个包含按钮 child 参数的组件，用于取代按钮原本的子组件。

返回的组件会按照按钮的 [ButtonStyle.shape] 裁剪，按照按钮的 [ButtonStyle.padding] 内缩，并按照按钮的 [ButtonStyle.alignment] 对齐。

另请参阅：

- [backgroundBuilder]，用于创建一个与按钮大小相同、且分层显示在按钮子组件后面的组件。
- [ButtonStyleButton.clipBehavior]，了解更多关于配置裁剪的信息。

### foregroundColor

按钮的 [Text] 后代组件所使用的颜色。

此颜色通常会取代 [textStyle] 的颜色使用。所有根据 [ButtonStyle] 值计算默认样式的组件都会计算一个默认的 [foregroundColor]，并使用它而非 [textStyle] 的颜色。

### iconAlignment

按钮图标的对齐方式。

此属性支持以下按钮类型：

- [ElevatedButton.icon]。
- [FilledButton.icon]。
- [FilledButton.tonalIcon]。
- [OutlinedButton.icon]。
- [TextButton.icon]。

另请参阅：

- [IconAlignment]，了解更多关于不同图标对齐方式的信息。

### iconColor

按钮内图标的颜色。

### iconSize

按钮内图标的大小。

### maximumSize

按钮自身的最大尺寸。

此属性值为 [Size.infinite] 或 null 表示按钮的最大尺寸不受约束。

此值必须大于或等于 [minimumSize]。

### minimumSize

应用 [visualDensity] 之前，按钮自身的最小尺寸。

按钮所处矩形区域的大小可能会因 [tapTargetSize] 而更大。

此值必须小于或等于 [maximumSize]。

最小尺寸会根据 [visualDensity] 自动调整。

当视觉密度为 [VisualDensity.compact] 时，最小尺寸在两个维度上都会缩小 8 像素。

当视觉密度为 [VisualDensity.comfortable] 时，最小尺寸是 [minimumSize] 在两个维度上缩小 4 像素后的值。

当视觉密度为 [VisualDensity.standard] 时，最小尺寸即为 [minimumSize]。

### mouseCursor

鼠标指针进入或悬停在此按钮的 [InkWell] 上时使用的光标样式。

### overlayColor

通常用于表示按钮处于聚焦、悬停或按下状态的高亮颜色。

### padding

按钮边界与其子组件之间的内边距。

默认或用户指定的内边距的垂直部分会根据 [visualDensity] 自动调整。

当视觉密度为 [VisualDensity.compact] 时，顶部和底部内缩会减少 8 像素；如果缩减后结果为负数，则设为 0 像素。例如：视觉密度在桌面端和 Web 端默认是 [VisualDensity.compact]，所以如果提供的内边距顶部和底部各为 16 像素，会缩减为 8 像素；如果提供的内边距为 4 像素，结果将是顶部和底部都没有内边距。

当视觉密度为 [VisualDensity.comfortable] 时，顶部和底部内缩会减少 4 像素；如果缩减后结果为负数，则设为 0 像素。

当视觉密度为 [VisualDensity.standard] 时，顶部和底部内缩不做改变。视觉密度在移动端默认是 [VisualDensity.standard]。

更多详情请参阅 [ThemeData.visualDensity]。

### shadowColor

按钮 [Material] 的阴影颜色。

Material 的高度阴影在深色主题下可能难以看清，因此按钮类默认会添加一层半透明叠加层来表示高度。参阅 [ThemeData.applyElevationOverlayColor]。

### shape

按钮底层 [Material] 的形状。

此形状与 [side] 结合，用于创建带有轮廓装饰的形状。

### side

按钮轮廓的颜色和粗细。

此值与 [shape] 结合，用于创建带有轮廓装饰的形状。

### splashFactory

创建 [InkWell] 的水波纹（splash）工厂，用于定义响应点击时出现的"墨水"波纹效果的外观。

使用 [NoSplash.splashFactory] 可以禁用水波纹渲染。例如：

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(
    splashFactory: NoSplash.splashFactory,
  ),
  onPressed: () { },
  child: const Text('No Splash'),
)
```

### surfaceTintColor

按钮 [Material] 的表面色调（surface tint）颜色。

更多详情请参阅 [Material.surfaceTintColor]。

### tapTargetSize

配置按钮可被按下区域的最小尺寸。

如果 [tapTargetSize] 大于 [minimumSize]，按钮会包含一层可响应点击的透明边距。

始终默认为 [ThemeData.materialTapTargetSize]。

### textStyle

按钮的 [Text] 后代组件所使用的样式。

[textStyle] 的颜色通常不会被直接使用，而是使用 [foregroundColor]。

### visualDensity

定义按钮布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}

另请参阅：

- [ThemeData.visualDensity]，用于为 [Theme] 内的所有组件指定 [visualDensity]。

## 实例方法

### copyWith

```dart
ButtonStyle copyWith({
  WidgetStateProperty<TextStyle?>? textStyle,
  WidgetStateProperty<Color?>? backgroundColor,
  WidgetStateProperty<Color?>? foregroundColor,
  WidgetStateProperty<Color?>? overlayColor,
  WidgetStateProperty<Color?>? shadowColor,
  WidgetStateProperty<Color?>? surfaceTintColor,
  WidgetStateProperty<double?>? elevation,
  WidgetStateProperty<EdgeInsetsGeometry?>? padding,
  WidgetStateProperty<Size?>? minimumSize,
  WidgetStateProperty<Size?>? fixedSize,
  WidgetStateProperty<Size?>? maximumSize,
  WidgetStateProperty<Color?>? iconColor,
  WidgetStateProperty<double?>? iconSize,
  IconAlignment? iconAlignment,
  WidgetStateProperty<BorderSide?>? side,
  WidgetStateProperty<OutlinedBorder?>? shape,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? tapTargetSize,
  Duration? animationDuration,
  bool? enableFeedback,
  AlignmentGeometry? alignment,
  InteractiveInkFeatureFactory? splashFactory,
  ButtonLayerBuilder? backgroundBuilder,
  ButtonLayerBuilder? foregroundBuilder,
})
```

返回此 ButtonStyle 的一个副本，并将给定字段替换为新值。

### merge

```dart
ButtonStyle merge(ButtonStyle? style)
```

返回此 ButtonStyle 的一个副本，其中 [style] 里非空的字段会替换此 ButtonStyle 中对应的空字段。

换句话说，[style] 用于填充此 ButtonStyle 中未指定（为 null）的字段。
</content>
