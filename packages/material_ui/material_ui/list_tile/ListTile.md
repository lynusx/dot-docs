---
title: ListTile
slug: ListTile-class
---

一个高度固定的单行条目，通常包含一些文本以及前导或尾随图标。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=l8dj0yPBvgQ) 上了解更多关于 [ListTile] 的信息。

列表条目包含一到三行文本，两侧可以选择性地搭配图标或其他组件（例如复选框）。条目的图标（或其他组件）通过 [leading] 和 [trailing] 参数定义。第一行文本不是可选的，通过 [title] 指定。[subtitle] 的值是_可选的_，会占用为额外一行文本预留的空间，如果 [isThreeLine] 为 true，则占用两行。如果 [dense] 为 true，此条目的整体高度以及包裹 [title] 和 [subtitle] 组件的 [DefaultTextStyle] 大小都会缩小。

调用方有责任确保 [title] 不换行，并确保 [subtitle] 不换行（当 [isThreeLine] 为 false 时）或换行为两行（当其为 true 时）。

[leading] 和 [trailing] 组件的高度根据 [Material 规范](https://material.io/design/components/lists.html) 进行约束。出于无障碍访问的考虑，单行 ListTile 是一个例外。请参见下方示例，了解如何同时遵循 Material 规范和无障碍访问要求。

[leading] 和 [trailing] 组件可以在水平方向上任意扩展，因此请确保对它们施加合适的约束。

列表条目通常用于 [ListView]，或在 [Drawer] 和 [Card] 中以 [Column] 的形式排列。

此组件需要组件树中存在一个 [Material] 祖先组件才能完成自身的绘制，该祖先通常由应用的 [Scaffold] 提供。[tileColor]、[selectedTileColor]、[focusColor] 和 [hoverColor] 并非由 [ListTile] 自身绘制，而是由祖先 [Material] 组件绘制。这种情况下，可以在 [ListTile] 外面包裹一个 [Material] 组件，例如：

<callout-box>

```dart
const ColoredBox(
  color: Colors.green,
  child: Material(
    child: ListTile(
      title: Text('ListTile with red background'),
      tileColor: Colors.red,
    ),
  ),
)
```

</callout-box>

## 用 [Material] 包裹 [ListTile] 时的性能考量

单独用 [Material] 包裹大量 [ListTile] 的开销很大。应尽量只包裹确实需要的 [ListTile]，或尽可能引入一个公共的 [Material] 祖先。

要为 [tileColor]、[selectedTileColor]、[focusColor] 和 [hoverColor] 添加动画效果，[ListTile] 必须被包裹在 [Material] 组件中，因为这些颜色并非由列表条目自身绘制，而是由祖先 material 组件绘制。

<callout-box>

此示例展示了如何将 [ListTile] 包裹在 [Material] 组件中以实现颜色动画效果。

{@macro material_ui.dartpad_guide}

{@example /example/lib/list_tile/list_tile.0.dart#body}

</callout-box>

<callout-box>

此示例使用 [ListView] 演示了 [Card] 中 [ListTile] 的不同配置方式。

![ListTile 的不同变体](https://flutter.github.io/assets-for-api-docs/assets/material/list_tile.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/list_tile/list_tile.1.dart#body}

</callout-box>

<callout-box>

此示例展示了如何使用 [ThemeData.useMaterial3] 标志创建 [ListTile]，具体说明见：https://m3.material.io/components/lists/overview 。

{@macro material_ui.dartpad_guide}

{@example /example/lib/list_tile/list_tile.2.dart#body}

</callout-box>

<callout-box>

此示例展示了 [ListTile] 的 [textColor] 和 [iconColor] 如何使用 [WidgetStateColor] 颜色，在 [ListTile] 启用、选中或禁用时改变文本和图标的颜色。

{@macro material_ui.dartpad_guide}

{@example /example/lib/list_tile/list_tile.3.dart#body}

</callout-box>

<callout-box>

此示例展示了如何使用 [ListTile.titleAlignment] 配置 [leading] 和 [trailing] 组件相对于 [title] 和 [subtitle] 组件的对齐方式。

{@macro material_ui.dartpad_guide}

{@example /example/lib/list_tile/list_tile.4.dart#body}

</callout-box>

<callout-box>

要在 [Row] 中使用 [ListTile]，需要将其包裹在 [Expanded] 组件中。[ListTile] 要求固定的宽度约束，而 [Row] 不会对其子组件施加约束。

```dart
const Row(
  children: <Widget>[
    Expanded(
      child: ListTile(
        leading: FlutterLogo(),
        title: Text('These ListTiles are expanded '),
      ),
    ),
    Expanded(
      child: ListTile(
        trailing: FlutterLogo(),
        title: Text('to fill the available space.'),
      ),
    ),
  ],
)
```

</callout-box>

<callout-box>

条目可以设计得更加复杂。下面是一个可以点击的条目，但当 `_act` 变量不等于 2 时它会被禁用。当条目被点击时，整行会出现水波纹效果（参见 [InkWell]）。

```dart
ListTile(
  leading: const Icon(Icons.flight_land),
  title: const Text("Trix's airplane"),
  subtitle: _act != 2 ? const Text('The airplane is only in Act II.') : null,
  enabled: _act == 2,
  onTap: () { /* react to the tile being tapped */ }
)
```

</callout-box>

为满足无障碍访问要求，可点击的 [leading] 和 [trailing] 组件尺寸至少要达到 48×48。但按照 Material 规范，单行 ListTile 中 [trailing] 和 [leading] 组件在视觉上的高度最多应为 32（[dense]: true）或 40（[dense]: false），这可能与无障碍访问要求产生冲突。

因此，单行 ListTile 允许 [leading] 和 [trailing] 组件的高度受 ListTile 高度的约束。这样便可以创建足够大、可点击的 [leading] 和 [trailing] 组件，但需要开发者自行确保其组件符合 Material 规范。

<callout-box>

下面是一个单行、非 [dense] 的 ListTile 示例，其中包含一个可点击的前导组件，该组件同时满足无障碍访问要求和 Material 规范。若要将下面的用例调整为单行 [dense] 的 ListTile，请将垂直内边距调整为 8.0。

```dart
ListTile(
  leading: GestureDetector(
    behavior: HitTestBehavior.translucent,
    onTap: () {},
    child: Container(
      width: 48,
      height: 48,
      padding: const EdgeInsets.symmetric(vertical: 4.0),
      alignment: Alignment.center,
      child: const CircleAvatar(),
    ),
  ),
  title: const Text('title'),
  dense: false,
)
```

</callout-box>

## ListTile 的布局不完全符合我的需求

如果 ListTile 对其元素的内边距和定位方式不完全符合你的需求，可以很容易地结合其他组件（例如 [Row] 和 [Column]）创建自定义的列表条目。

<callout-box>

下面是一个自定义列表条目的示例，它使用 [Expanded] 和 [Container] 组件模拟了类似 YouTube 相关视频的列表条目。

{@macro material_ui.dartpad_guide}

{@example /example/lib/list_tile/custom_list_item.0.dart#body}

</callout-box>

<callout-box>

下面是一个具有多行标题和副标题的文章列表条目示例。它利用 [Row] 和 [Column]，以及 [Expanded] 和 [AspectRatio] 组件来组织布局。

{@macro material_ui.dartpad_guide}

{@example /example/lib/list_tile/custom_list_item.1.dart#body}

</callout-box>

另请参阅：

- [ListTileTheme]，定义 [ListTile] 的视觉属性。
- [ListView]，可以在一个可滚动列表中显示任意数量的 [ListTile]。
- [CircleAvatar]，显示表示人物的图标，常用作 ListTile 的 [leading] 元素。
- [Card]，可与 [Column] 搭配使用以显示若干个 [ListTile]。
- [Divider]，可用于分隔 [ListTile]。
- [ListTile.divideTiles]，一个用于在 [ListTile] 之间插入 [Divider] 的实用工具。
- [CheckboxListTile]、[RadioListTile] 和 [SwitchListTile]，将 [ListTile] 与其他控件结合的组件。
- Material 3 的 [ListTile] 规范参见 <https://m3.material.io/components/lists/specs>，Material 2 的 [ListTile] 规范参见 <https://material.io/design/components/lists.html>
- 实用指南：[使用列表](https://docs.flutter.dev/cookbook/lists/basic-list)
- 实用指南：[实现滑动删除](https://docs.flutter.dev/cookbook/gestures/dismissible)

## 构造函数

### new

```dart
const ListTile({
  super.key,
  Widget? leading,
  Widget? title,
  Widget? subtitle,
  Widget? trailing,
  bool? isThreeLine,
  bool? dense,
  VisualDensity? visualDensity,
  ShapeBorder? shape,
  ListTileStyle? style,
  Color? selectedColor,
  Color? iconColor,
  Color? textColor,
  TextStyle? titleTextStyle,
  TextStyle? subtitleTextStyle,
  TextStyle? leadingAndTrailingTextStyle,
  EdgeInsetsGeometry? contentPadding,
  bool enabled = true,
  GestureTapCallback? onTap,
  GestureLongPressCallback? onLongPress,
  ValueChanged<bool>? onFocusChange,
  MouseCursor? mouseCursor,
  bool selected = false,
  Color? focusColor,
  Color? hoverColor,
  Color? splashColor,
  FocusNode? focusNode,
  bool autofocus = false,
  Color? tileColor,
  Color? selectedTileColor,
  bool? enableFeedback,
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  double? minTileHeight,
  ListTileTitleAlignment? titleAlignment,
  bool internalAddSemanticForOnTap = true,
  MaterialStatesController? statesController,
})
```

创建一个列表条目。

如果 [isThreeLine] 为 true，则 [subtitle] 不能为空。

要求其祖先组件之一为 [Material] 组件。

## 静态方法

### divideTiles

```dart
Iterable<Widget> divideTiles({
  BuildContext? context,
  required Iterable<Widget> tiles,
  Color? color,
})
```

在每个条目之间添加一像素宽的边框。如果未指定颜色，则使用上下文所在 [Theme] 的 [ThemeData.dividerColor]。

另请参阅：

- [Divider]，可用于手动实现这种效果。

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### contentPadding

条目的内部内边距。

用于设置 [ListTile] 内容（即 [leading]、[title]、[subtitle] 和 [trailing] 组件）的内缩距离。

如果此属性为空，则使用 [ListTileThemeData.contentPadding]。如果该值也为空，且 [ThemeData.useMaterial3] 为 true，则使用默认值 `EdgeInsetsDirectional.only(start: 16.0, end: 24.0)`。否则使用默认值 `EdgeInsets.symmetric(horizontal: 16.0)`。

### dense

{@template material_ui.ListTile.dense}
此列表条目是否属于垂直密集列表的一部分。

如果此属性为空，则其值基于 [ListTileTheme.dense]。

密集列表条目默认高度较小。

当 [ThemeData.useMaterial3] 为 true 时，不建议将 [dense] 设置为 true。
{@endtemplate}

### enableFeedback

{@template material_ui.ListTile.enableFeedback}
检测到手势时是否应提供声音和/或触觉反馈。

例如，在 Android 上，当启用反馈时，点击会产生咔嗒声，长按会产生短暂振动。

如果为空，默认值为 true。
{@endtemplate}

另请参阅：

- [Feedback]，用于为特定操作提供平台特定的反馈。

### enabled

此列表条目是否可交互。

如果为 false，此列表条目会使用当前 [Theme] 中的禁用颜色进行样式设置，且 [onTap] 和 [onLongPress] 回调不会生效。

### focusColor

条目 [Material] 获得输入焦点时的颜色。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### horizontalTitleGap

{@template material_ui.ListTile.horizontalTitleGap}
标题与前导/尾随组件之间的水平间距。

如果为空，则使用 [ListTileTheme.horizontalTitleGap] 的值。如果该值也为空，则使用默认值 16。
{@endtemplate}

### hoverColor

有指针悬停在条目 [Material] 上时的颜色。

### iconColor

定义 [leading] 和 [trailing] 图标的默认颜色。

如果此属性为空且 [selected] 为 false，则使用 [ListTileThemeData.iconColor]。如果该值也为空，且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.onSurfaceVariant]；否则如果 [ThemeData.brightness] 为 [Brightness.light]，则使用 [Colors.black54]；如果 [ThemeData.brightness] 为 [Brightness.dark]，则该值为空。

如果此属性为空且 [selected] 为 true，则使用 [ListTileThemeData.selectedColor]。如果该值也为空，则使用 [ColorScheme.primary]。

如果此颜色是 [WidgetStateColor]，将根据 [WidgetState.selected] 和 [WidgetState.disabled] 状态进行解析。

另请参阅：

- [ListTileTheme.of]，返回最近 [ListTileTheme] 的 [ListTileThemeData]。

### internalAddSemanticForOnTap

如果提供了 onTap，是否在语义信息中添加 button:true。这是一个临时标志，用于协助改变 ListTile onTap 语义的行为。

### isThreeLine

此列表条目是否用于显示三行文本。

如果为 true，则 [subtitle] 不能为空（因为它预期提供第二行和第三行文本）。

如果为 false，当 subtitle 为空时该条目视为单行，当 subtitle 非空时视为两行。

对 [title] 和 [subtitle] 使用 [Text] 组件时，可以使用 [Text.maxLines] 强制限定行数。

另请参阅：

- [ListTileTheme.of]，返回最近 [ListTileTheme] 的 [ListTileThemeData]。

### leading

在标题之前显示的组件。

通常是一个 [Icon] 或 [CircleAvatar] 组件。

### leadingAndTrailingTextStyle

ListTile 中 [leading] 和 [trailing] 的文本样式。

如果此属性为空，则使用 [ListTileThemeData.leadingAndTrailingTextStyle]。如果该值也为空，且 [ThemeData.useMaterial3] 为 true，则使用颜色为 [ColorScheme.onSurfaceVariant] 的 [TextTheme.labelSmall]；否则使用 [TextTheme.bodyMedium]。

### minLeadingWidth

{@template material_ui.ListTile.minLeadingWidth}
为 [ListTile.leading] 组件分配的最小宽度。

如果为空，则使用 [ListTileTheme.minLeadingWidth] 的值。如果该值也为空，则使用默认值 40。
{@endtemplate}

### minTileHeight

{@template material_ui.ListTile.minTileHeight}
为 [ListTile] 组件分配的最小高度。

如果此值为空，一行、两行、三行文本的默认条目高度分别为 56.0、72.0 和 88.0。如果 `isDense` 为 true，这些默认值会变为 48.0、64.0 和 76.0。视觉密度值或较大的标题也会调整默认条目高度。
{@endtemplate}

### minVerticalPadding

{@template material_ui.ListTile.minVerticalPadding}
标题和副标题组件上下方向的最小内边距。

如果为空，则使用 [ListTileTheme.minVerticalPadding] 的值。如果该值也为空，则使用默认值 4。
{@endtemplate}

### mouseCursor

{@template material_ui.ListTile.mouseCursor}
鼠标指针进入或悬停在该组件上时的光标样式。

如果 [mouseCursor] 是 [WidgetStateMouseCursor]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.selected]。
- [WidgetState.disabled]。
  {@endtemplate}

如果为空，则使用 [ListTileThemeData.mouseCursor] 的值。如果该值也为空，则使用 [WidgetStateMouseCursor.clickable]。

### onFocusChange

{@macro cupertino_ui.inkwell.onFocusChange}

### onLongPress

当用户长按此列表条目时调用。

如果 [enabled] 为 false，则不生效。

### onTap

当用户点击此列表条目时调用。

如果 [enabled] 为 false，则不生效。

### selected

如果此条目同时处于 [enabled] 状态，图标和文本将以相同颜色渲染。

默认情况下，选中颜色为主题的主色。可以通过 [ListTileTheme] 覆盖选中颜色。

<callout-box>

下面是一个使用 [StatefulWidget] 跟踪选中索引，并据此设置相应 [ListTile] 的 [selected] 属性的示例。

{@macro material_ui.dartpad_guide}

{@example /example/lib/list_tile/list_tile.selected.0.dart#body}

</callout-box>

### selectedColor

定义列表条目被选中时，图标和文本使用的颜色。

如果此属性为空，则使用 [ListTileThemeData.selectedColor]。如果该值也为空，则使用 [ColorScheme.primary]。

另请参阅：

- [ListTileTheme.of]，返回最近 [ListTileTheme] 的 [ListTileThemeData]。

### selectedTileColor

定义当 [selected] 为 true 时 `ListTile` 的背景色。

如果该值为空，[selectedTileColor] 会被设置为 [ListTileTheme.selectedTileColor]（如果非空），如果为空则设置为 [Colors.transparent]。

### shape

{@template material_ui.ListTile.shape}
定义条目的 [InkWell.customBorder] 和 [Ink.decoration] 形状。
{@endtemplate}

如果此属性为空，则使用 [ListTileThemeData.shape]。如果该值也为空，则使用矩形 [Border]。

另请参阅：

- [ListTileTheme.of]，返回最近 [ListTileTheme] 的 [ListTileThemeData]。

### splashColor

条目 [Material] 的水波纹颜色。

### statesController

{@macro material_ui.inkwell.statesController}

### style

定义 [title] 使用的字体。

如果此属性为空，则使用 [ListTileThemeData.style]。如果该值也为空，则使用 [ListTileStyle.list]。

另请参阅：

- [ListTileTheme.of]，返回最近 [ListTileTheme] 的 [ListTileThemeData]。

### subtitle

显示在标题下方的附加内容。

通常是一个 [Text] 组件。

如果 [isThreeLine] 为 false，此内容不应换行。

如果 [isThreeLine] 为 true，应配置为最多占用两行。例如，可以使用 [Text.maxLines] 强制限定行数。

副标题的默认 [TextStyle] 依据 [TextTheme.bodyMedium]，但 [TextStyle.color] 除外。[TextStyle.color] 取决于 [enabled] 和 [selected] 的值。

当 [enabled] 为 false 时，文本颜色设置为 [ThemeData.disabledColor]。

当 [selected] 为 false 时，如果 [ListTileTheme.textColor] 非空，文本颜色设置为该值；如果 [ListTileTheme.textColor] 为空，则设置为 [TextTheme.bodySmall] 的颜色。

### subtitleTextStyle

ListTile 中 [subtitle] 的文本样式。

如果此属性为空，则使用 [ListTileThemeData.subtitleTextStyle]。如果该值也为空，且 [ThemeData.useMaterial3] 为 true，则使用颜色为 [ColorScheme.onSurfaceVariant] 的 [TextTheme.bodyMedium]；否则使用颜色为 [TextTheme.bodySmall] 的 [TextTheme.bodyMedium]。

### textColor

定义 [title]、[subtitle]、[leading] 和 [trailing] 的文本颜色。

如果此属性为空且 [selected] 为 false，则使用 [ListTileThemeData.textColor]。如果该值也为空，则 [title]、[subtitle]、[leading] 和 [trailing] 使用默认文本颜色。但对于 [subtitle]，如果 [ThemeData.useMaterial3] 为 false，则使用 [TextTheme.bodySmall]。

如果此属性为空且 [selected] 为 true，则使用 [ListTileThemeData.selectedColor]。如果该值也为空，则使用 [ColorScheme.primary]。

如果此颜色是 [WidgetStateColor]，将根据 [WidgetState.selected] 和 [WidgetState.disabled] 状态进行解析。

另请参阅：

- [ListTileTheme.of]，返回最近 [ListTileTheme] 的 [ListTileThemeData]。

### tileColor

{@template material_ui.ListTile.tileColor}
定义当 [selected] 为 false 时 `ListTile` 的背景色。

如果此属性为空且 [selected] 为 false，则使用 [ListTileThemeData.tileColor]。如果该值也为空且 [selected] 为 true，则使用 [selectedTileColor]。如果该值也为空，则使用 [ListTileTheme.selectedTileColor]，否则使用 [Colors.transparent]。

{@endtemplate}

### title

列表条目的主要内容。

通常是一个 [Text] 组件。

不应换行。要强制限定为单行，请使用 [Text.maxLines]。

### titleAlignment

定义 [ListTile.leading] 和 [ListTile.trailing] 相对于 [ListTile] 标题（[ListTile.title] 和 [ListTile.subtitle]）的垂直对齐方式。

如果此属性为空，则使用 [ListTileThemeData.titleAlignment]。如果该值也为空，则使用 [ListTileTitleAlignment.threeLine]。

另请参阅：

- [ListTileTheme.of]，返回最近 [ListTileTheme] 的 [ListTileThemeData]。

### titleTextStyle

ListTile 中 [title] 的文本样式。

如果此属性为空，则使用 [ListTileThemeData.titleTextStyle]。如果该值也为空，且 [ThemeData.useMaterial3] 为 true，则使用颜色为 [ColorScheme.onSurface] 的 [TextTheme.bodyLarge]。否则，如果 ListTile 的样式为 [ListTileStyle.list]，则使用 [TextTheme.titleMedium]；如果 ListTile 的样式为 [ListTileStyle.drawer]，则使用 [TextTheme.bodyLarge]。

### trailing

在标题之后显示的组件。

通常是一个 [Icon] 组件。

要显示右对齐的元数据（假设阅读顺序为从左到右；从右到左阅读顺序则为左对齐），可以考虑使用一个采用 [CrossAxisAlignment.baseline] 对齐方式的 [Row]，其第一项为 [Expanded]，第二个子组件为元数据文本，而不是使用 [trailing] 属性。

### visualDensity

定义列表条目布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}

另请参阅：

- [ThemeData.visualDensity]，用于为 [Theme] 内的所有组件指定 [visualDensity]。
