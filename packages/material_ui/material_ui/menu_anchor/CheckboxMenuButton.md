---
title: CheckboxMenuButton
slug: CheckboxMenuButton-class
---

一个菜单项，将 [Checkbox] 组件与 [MenuItemButton] 结合在一起。

要将复选框的样式与按钮分开设置，可添加一个 [CheckboxTheme] 祖先组件。

<callout-box>

此示例展示了一个带复选框的菜单，勾选后会在应用主体中显示一条消息。

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/checkbox_menu_button.0.dart#body}

</callout-box>

另请参阅：

- [MenuBar]，用于创建级联菜单项菜单栏的组件。
- [MenuAnchor]，用于定义可承载级联菜单的区域的组件。

## 构造函数

### new

```dart
const CheckboxMenuButton({
  super.key,
  required bool? value,
  bool tristate = false,
  bool isError = false,
  required ValueChanged<bool?>? onChanged,
  ValueChanged<bool>? onHover,
  ValueChanged<bool>? onFocusChange,
  FocusNode? focusNode,
  MenuSerializableShortcut? shortcut,
  ButtonStyle? style,
  MaterialStatesController? statesController,
  Clip clipBehavior = Clip.none,
  Widget? trailingIcon,
  bool closeOnActivate = true,
  required Widget? child,
})
```

创建一个 const 的 [CheckboxMenuButton]。

[child]、[value] 和 [onChanged] 属性是必需的。

## 实例属性

### child

显示在此按钮中央的组件。

通常是使用 [Text] 组件显示的按钮标签。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.none]。

### closeOnActivate

{@macro material_ui.menu_anchor.closeOnActivate}

### enabled

无设置器
按钮是否启用。

要启用按钮，将其 [onChanged] 属性设置为非空值即可。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### isError

如果为 true，表示此复选框需要显示错误状态。

为 true 时，复选框会使用不同的默认容器颜色和勾选标记颜色。此属性仅在 [ThemeData.useMaterial3] 设置为 true 时生效。

默认值为 false。

### onChanged

当复选框的值应发生变化时调用。

复选框会将新值传递给该回调，但并不会立即改变状态，需等父组件用新值重建该复选框后状态才会真正改变。

如果此回调为 null，则该菜单项会显示为禁用状态，不响应输入手势。

点击复选框时，如果 [tristate] 为 false（默认值），则 [onChanged] 回调会被赋以 `!value`。如果 [tristate] 为 true，该回调会在 false、true、null 之间循环切换，然后再回到 false。

传入 [onChanged] 的回调应使用 [State.setState] 方法更新父级 [StatefulWidget] 的状态，以便父组件重建，例如：

```dart
CheckboxMenuButton(
  value: _throwShotAway,
  child: const Text('THROW'),
  onChanged: (bool? newValue) {
    setState(() {
      _throwShotAway = newValue!;
    });
  },
)
```

### onFocusChange

焦点发生变化时调用的处理函数。

此组件的节点获得焦点时调用并传入 true，失去焦点时传入 false。

### onHover

当指针进入或离开按钮响应区域时调用。

指针进入按钮区域时传给回调的值为 true，指针离开时为 false。

### shortcut

用于选中此 [MenuItemButton] 的可选快捷键。

{@macro material_ui.MenuBar.shortcuts_note}

### statesController

{@macro material_ui.inkwell.statesController}

### style

自定义此按钮的外观。

此样式中非空的属性会覆盖 [MenuItemButton.themeStyleOf] 和 [MenuItemButton.defaultStyleOf] 中对应的属性。解析为非空值的 [WidgetStateProperty] 同样会覆盖 [MenuItemButton.themeStyleOf] 和 [MenuItemButton.defaultStyleOf] 中对应的 [WidgetStateProperty]。

默认值为 null。

### trailingIcon

在 [child] 标签之后显示的可选图标。

### tristate

如果为 true，则复选框的 [value] 可以是 true、false 或 null。

当值为 null 时，[CheckboxMenuButton] 会显示一个短横线。

当三态复选框（[tristate] 为 true）被点击时，如果当前值为 false，其 [onChanged] 回调会被赋以 true；如果当前值为 true，则赋以 null；如果当前值为 null，则赋以 false（即点击时按 false => true => null => false 循环切换）。

如果 tristate 为 false（默认值），[value] 不能为 null。

### value

此复选框是否已勾选。

当 [tristate] 为 true 时，值为 null 对应中间状态。当 [tristate] 为 false 时，此值不能为 null。
