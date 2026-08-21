---
title: DropdownMenu
slug: DropdownMenu-class
---

一个可以从 [TextField] 打开的下拉菜单。选中的菜单项会显示在该文本框中。

可以在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=giV9AbM2gd8)上了解更多关于 [DropdownMenu] 的信息。

此组件用于帮助用户从菜单中做出选择，并将所选项放入文本输入框中。用户还可以根据输入的文本过滤列表，或在菜单列表中搜索某一项。

菜单由一系列 [DropdownMenuEntry] 组成。用户可以为每个条目提供标签、前置图标或后置图标等信息。[TextField] 会根据菜单条目的选择结果进行更新。如果所选条目被禁用，文本框将保持为空。

当下拉菜单获得焦点时，可以通过按上下方向键进行遍历。在此过程中，对应的项会被高亮显示，文本框也会随之更新。遍历时会跳过已禁用的项。

如果列表中的项无法一次性全部显示，菜单可以滚动。

<callout-box>

此示例演示了如何显示描边（outlined）[DropdownMenu] 和填充（filled）[DropdownMenu]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/dropdown_menu/dropdown_menu.0.dart#body}

</callout-box>

另请参阅：

- [MenuAnchor]，用于标记一组子菜单的"锚点"的组件。[DropdownMenu] 使用一个 [TextField] 作为"锚点"。
- [TextField]，使用 [InputDecoration] 的文本输入组件。
- [DropdownMenuEntry]，用于构建 [DropdownMenu] 列表中的 [MenuItemButton]。

## 构造函数

### new

```dart
const DropdownMenu({
  super.key,
  bool enabled = true,
  double? width,
  double? menuHeight,
  Widget? leadingIcon,
  Widget? trailingIcon,
  bool showTrailingIcon = true,
  FocusNode? trailingIconFocusNode,
  Widget? label,
  String? hintText,
  String? helperText,
  String? errorText,
  Widget? selectedTrailingIcon,
  bool enableFilter = false,
  bool enableSearch = true,
  TextInputType? keyboardType,
  TextStyle? textStyle,
  TextAlign textAlign = TextAlign.start,
  Object? inputDecorationTheme,
  DropdownMenuDecorationBuilder? decorationBuilder,
  MenuStyle? menuStyle,
  TextEditingController? controller,
  T? initialSelection,
  ValueChanged<T?>? onSelected,
  FocusNode? focusNode,
  bool? requestFocusOnTap,
  bool selectOnly = false,
  EdgeInsetsGeometry? expandedInsets,
  FilterCallback<T>? filterCallback,
  SearchCallback<T>? searchCallback,
  Offset? alignmentOffset,
  required List<DropdownMenuEntry<T>> dropdownMenuEntries,
  List<TextInputFormatter>? inputFormatters,
  DropdownMenuCloseBehavior closeBehavior = DropdownMenuCloseBehavior.all,
  int? maxLines = 1,
  TextInputAction? textInputAction,
  double? cursorHeight,
  String? restorationId,
  MenuController? menuController,
  EdgeInsets scrollPadding = const EdgeInsets.all(20.0),
})
```

创建一个 const 的 [DropdownMenu]。

可以通过 [leadingIcon]、[trailingIcon] 和 [selectedTrailingIcon] 属性自定义文本框中的前置和后置图标。它们会被传递给 [InputDecoration] 的相应属性，并覆盖 [InputDecoration.prefixIcon] 和 [InputDecoration.suffixIcon] 中的值。

除了前置和后置图标外，还可以通过 [inputDecorationTheme] 属性配置文本框，通过 [menuStyle] 配置菜单。

## 实例属性

### alignmentOffset

{@macro material_ui.MenuAnchor.alignmentOffset}

### closeBehavior

定义选中某一项时下拉菜单的关闭行为。

关闭行为可以设置为：

- [DropdownMenuCloseBehavior.all]：关闭组件树中所有已打开的菜单。
- [DropdownMenuCloseBehavior.self]：仅关闭当前的下拉菜单。
- [DropdownMenuCloseBehavior.none]：不关闭任何菜单。

此属性支持对菜单关闭行为进行细粒度控制，有助于创建嵌套或复杂的菜单结构。

默认为 [DropdownMenuCloseBehavior.all]。

### controller

控制菜单中正在编辑或选中的文本。

如果为 null，此组件会创建自己的 [TextEditingController]。

### cursorHeight

{@macro flutter.widgets.editableText.cursorHeight}

### decorationBuilder

用于创建传递给文本框的 [InputDecoration] 的构建函数。

如果为此属性提供了值，且生成的 [InputDecoration.suffixIcon] 为 null，则会分配一个默认的 [IconButton] 作为后缀图标。如果显式定义了 [trailingIcon] 和 [selectedTrailingIcon]，此按钮的图标会使用它们；否则，折叠状态下默认使用 [Icons.arrow_drop_down]，展开状态下默认使用 [Icons.arrow_drop_up]。

如果为 null，默认的构建函数会创建如下装饰：

- [InputDecoration.label] 设置为 [label]。
- [InputDecoration.hintText] 设置为 [hintText]。
- [InputDecoration.helperText] 设置为 [helperText]。
- [InputDecoration.errorText] 设置为 [errorText]。
- [InputDecoration.prefixIcon] 设置为 [leadingIcon]。
- [InputDecoration.suffixIcon] 设置为一个 [IconButton]，如果定义了 [trailingIcon] 和 [selectedTrailingIcon] 则使用它们，否则使用 [Icons.arrow_drop_down] 和 [Icons.arrow_drop_up]。

### dropdownMenuEntries

[DropdownMenu] 中菜单项的描述。

这是一个必需参数。建议至少提供一个 [DropdownMenuEntry]。如果此列表为空，菜单将为空，仅保留内边距所占的空间。

### enableFilter

确定菜单列表是否可以根据文本输入进行过滤。

默认为 false。

### enableSearch

确定是否可以高亮显示与文本输入匹配的第一项。

默认为 true，因为搜索功能通常会被使用。

### enabled

确定 [DropdownMenu] 是否启用。

默认为 true。

<callout-box>

此示例演示了 [enabled] 和 [requestFocusOnTap] 属性如何影响文本框的悬停光标。

{@macro material_ui.dartpad_guide}

{@example /example/lib/dropdown_menu/dropdown_menu.2.dart#body}

</callout-box>

### errorText

显示在输入框和边框下方的错误提示文本。

如果非空，边框颜色会动画渐变为红色，并且不显示 [helperText]。

默认为 null。

另请参阅：

- [InputDecoration.errorText]，显示在 [InputDecorator.child] 和边框下方的文本。

### expandedInsets

将菜单文本框的宽度定义为等于其父组件的宽度，再加上指定内边距的水平宽度。

如果此属性为 null，文本框的宽度将由菜单项的宽度或 [DropdownMenu.width] 决定。如果此属性非 null，文本框的宽度将与父组件的宽度加上指定的内边距相匹配。如果此属性的值为 [EdgeInsets.zero]，文本框的宽度将与其父组件的宽度相同。

[expandedInsets] 的 top 和 bottom 会被忽略，只使用其 left 和 right 属性。

默认为 null。

### filterCallback

当 [DropdownMenu.enableFilter] 为 true 时，此回调用于计算过滤后的项目列表。

<callout-box>

在此示例中，`filterCallback` 返回包含去除首尾空格后的查询内容的项目。

```dart
DropdownMenu<Text>(
  enableFilter: true,
  filterCallback: (List<DropdownMenuEntry<Text>> entries, String filter) {
    final String trimmedFilter = filter.trim().toLowerCase();
      if (trimmedFilter.isEmpty) {
        return entries;
      }

      return entries
        .where((DropdownMenuEntry<Text> entry) =>
          entry.label.toLowerCase().contains(trimmedFilter),
        )
        .toList();
  },
  dropdownMenuEntries: const <DropdownMenuEntry<Text>>[],
)
```

</callout-box>

默认为 null。如果此参数为 null 且 [DropdownMenu.enableFilter] 属性设置为 true，则默认行为会返回一个过滤后的列表。该列表将包含与输入框中提供的文本匹配的项，比较时不区分大小写。当此参数非 null 时，`enableFilter` 必须设置为 true。

### focusNode

定义此组件的键盘焦点。

[focusNode] 是一个长期存在的对象，通常由 [StatefulWidget] 父组件管理。更多信息请参阅 [FocusNode]。

要将键盘焦点赋予此组件，请提供一个 [focusNode]，然后使用当前的 [FocusScope] 请求焦点：

```dart
FocusScope.of(context).requestFocus(myFocusNode);
```

点击该组件时会自动发生这一过程。

要在此组件获得或失去焦点时收到通知，请向 [focusNode] 添加一个监听器：

```dart
myFocusNode.addListener(() { print(myFocusNode.hasFocus); });
```

如果为 null，此组件会创建自己的 [FocusNode]。

## 键盘

请求焦点通常会导致键盘弹出（如果尚未显示）。

在 Android 上，用户可以通过系统返回按钮隐藏键盘，而不改变焦点。他们可以通过点击文本框来恢复键盘的可见性。用户可能会隐藏键盘并切换到物理键盘，也可能只是暂时需要把键盘移开，以露出被遮挡的内容。在这种情况下，再次请求焦点不会导致焦点发生变化，也不会使键盘可见。

如果此值非 null，[requestFocusOnTap] 的行为会被 [FocusNode.canRequestFocus] 属性覆盖。

### helperText

提供有关 [DropdownMenu] 的值的上下文信息的文本，例如说明该值将如何被使用。

如果非 null，该文本会显示在输入框下方，与 [errorText] 位置相同。如果指定了非 null 的 [errorText] 值，则不会显示帮助文本。

默认为 null。

另请参阅：

- [InputDecoration.helperText]，提供有关 [InputDecorator.child] 的值的上下文信息的文本。

### hintText

提示字段接受何种类型输入的文本。

默认为 null。

### initialSelection

用于初始选择的值。

此属性设置组件首次创建时下拉菜单的初始值。如果该值与某个 [dropdownMenuEntries] 匹配，对应的标签将显示在文本框中。

将此属性设置为 null 不会清空文本框。

如需以编程方式清空文本框，请使用 [TextEditingController] 并调用其 [TextEditingController.clear] 方法。

默认为 null。

另请参阅：

- [controller]，以编程方式清空或修改文本框内容时需要用到它。

### inputDecorationTheme

no setter
定义文本框周围显示的 [InputDecoration] 的默认外观。

默认显示为描边文本框。

### inputFormatters

可选的输入验证与格式化覆盖项。

当用户更改此组件所包含的文本时，格式化器会按提供的顺序运行。此参数发生变化时，新的格式化器不会立即生效，要等到用户下一次插入或删除文本时才会应用。当文本通过 [controller] 以编程方式更改时，格式化器不会运行。

另请参阅：

- [TextEditingController]，实现了 [Listenable] 接口，在 [TextEditingValue] 发生变化时通知其监听器。

### keyboardType

编辑文本时使用的键盘类型。

默认为 [TextInputType.text]。

### label

描述输入框的可选组件。

当输入框为空且未获得焦点时，标签会显示在输入框上方（即屏幕上可能输入文本的同一位置）。当输入框获得焦点（或字段非空）时，标签会上移，垂直方向紧邻输入框或位于其中央。

默认为 null。

### leadingIcon

文本输入框前方的可选图标。

默认为 null。如果此值非 null，菜单项会有额外的内边距，以便与文本框中的文本对齐。

### maxLines

指定 [DropdownMenu] 中所选值可以显示的最大行数。

如果提供的值为 1，文本将不会换行，而是水平滚动。默认为 1。

如果此值为 null，则行数没有限制，文本容器最初会预留一行的垂直空间，并随着输入更多行而自动增长，直至达到其约束的高度上限。

如果此值非 null，提供的值必须大于零。文本框会将输入限制为给定的行数，并占用足以容纳该行数的水平空间。

另请参阅：

- [TextField.maxLines]，指定 [TextField] 可以显示的最大行数。

### menuController

一个可选的控制器，允许从其他组件打开和关闭菜单。

### menuHeight

确定菜单的高度。

如果此值为 null，菜单会在屏幕上尽可能多地显示项目。

### menuStyle

定义菜单外观属性的 [MenuStyle]。

菜单的默认宽度设置为文本框的宽度。

### onSelected

进行选择时会调用此回调。

当用户选择某一项时，该回调会接收所选条目类型为 `T` 的值。也可能以 `null` 调用它，以表示选择已被清空或未选择任何项。

默认为 null。如果此回调本身为 null，组件仍会用所选标签更新文本框。

### requestFocusOnTap

确定下拉菜单是否会在触摸事件发生时请求焦点并显示屏幕虚拟键盘。

如果显式提供了 [focusNode]，则此属性会被忽略（此时行为由 [FocusNode.canRequestFocus] 控制）。

默认为 null，此时启用与平台相关的行为：

- 在移动平台上，其行为如同设置为 false；点击文本框并打开菜单不会引发焦点请求，虚拟键盘也不会出现。

- 在桌面平台上，其行为如同设置为 true；下拉菜单在激活时会获得焦点。

可以显式将此属性设置为 true 或 false 以覆盖默认行为。

<callout-box>

此示例演示了 [enabled] 和 [requestFocusOnTap] 属性如何影响文本框的悬停光标。

{@macro material_ui.dartpad_guide}

{@example /example/lib/dropdown_menu/dropdown_menu.2.dart#body}

</callout-box>

### restorationId

{@macro cupertino_ui.textfield.restorationId}

### scrollPadding

{@macro flutter.widgets.editableText.scrollPadding}

### searchCallback

当 [DropdownMenu.enableSearch] 为 true 时，此回调用于计算应高亮显示的搜索结果的索引。

<callout-box>

在此示例中，`searchCallback` 返回与查询内容完全匹配的搜索结果的索引。

```dart
DropdownMenu<Text>(
  searchCallback: (List<DropdownMenuEntry<Text>> entries, String query) {
    if (query.isEmpty) {
      return null;
    }
    final int index = entries.indexWhere((DropdownMenuEntry<Text> entry) => entry.label == query);

    return index != -1 ? index : null;
  },
  dropdownMenuEntries: const <DropdownMenuEntry<Text>>[],
)
```

</callout-box>

默认为 null。如果此值为 null 且 [DropdownMenu.enableSearch] 为 true，默认函数将返回第一个包含文本输入框内容的匹配结果的索引。

### selectOnly

确定下拉菜单是否表现为一个"选择器（select）"组件。

这在移动平台上很有用，因为下拉菜单在移动平台上通常被用作"选择器"组件（即用户只能从列表中选择，而不能编辑文本框来搜索或过滤）。

为 true 时，内部文本框为只读。

如果文本框同时是可获得焦点的（参见 [requestFocusOnTap]），还会激活以下行为：

- 在菜单关闭时按下 Enter 键会打开菜单。
- 装饰会反映焦点状态。

默认为 false。

### selectedTrailingIcon

文本框末端的可选图标，用于指示文本框已被按下。

默认为一个使用 [Icons.arrow_drop_up] 的 [Icon]。

### showTrailingIcon

指定 [DropdownMenu] 是否应显示 [trailingIcon]。

如果设置了 [trailingIcon]，[DropdownMenu] 将使用该后置图标；否则将创建一个默认的后置图标。

如果 [showTrailingIcon] 为 false，则 [trailingIconFocusNode] 必须为 null。

如果为 [decorationBuilder] 提供了值，且生成的 [InputDecoration.suffixIcon] 非 null，则 [showTrailingIcon] 不起作用。

默认为 true。

### textAlign

[DropdownMenu] 的 [TextField] 的文本对齐方式。

默认为 [TextAlign.start]。

### textInputAction

{@macro material_ui.TextField.textInputAction}

### textStyle

[DropdownMenu] 的 [TextField] 的文本样式。

如果下拉菜单主题的值为 null，则默认为整体主题的 [TextTheme.bodyLarge]。

### trailingIcon

文本框末端的可选图标。

默认为一个使用 [Icons.arrow_drop_down] 的 [Icon]。

如果 [showTrailingIcon] 为 false，则不会显示后置图标。

### trailingIconFocusNode

定义后置图标的 FocusNode。

如果 [showTrailingIcon] 为 false，则 [trailingIconFocusNode] 必须为 null。

[focusNode] 是一个长期存在的对象，通常由 [StatefulWidget] 父组件管理。更多信息请参阅 [FocusNode]。

要将键盘焦点赋予此组件，请提供一个 [focusNode]，然后使用当前的 [FocusScope] 请求焦点：

```dart
FocusScope.of(context).requestFocus(myFocusNode);
```

点击该组件时会自动发生这一过程。

要在此组件获得或失去焦点时收到通知，请向 [focusNode] 添加一个监听器：

```dart
myFocusNode.addListener(() { print(myFocusNode.hasFocus); });
```

如果为 null，此组件会创建自己的 [FocusNode]。

### width

确定 [DropdownMenu] 的宽度。

如果此值为 null，[DropdownMenu] 的宽度将与最宽菜单项的宽度加上前置/后置图标的宽度相同。
