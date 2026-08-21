---
title: RadioMenuButton
slug: RadioMenuButton-class
---

一种菜单项，将 [Radio] 组件与 [MenuItemButton] 组合在一起。

要让单选按钮的样式与整体按钮样式分开设置，可添加一个 [RadioTheme] 祖先。

<callout-box>

此示例展示了一个带三个单选按钮的菜单，这些按钮带有快捷键，选中时会改变页面主体的背景颜色。

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/radio_menu_button.0.dart#body}

</callout-box>

另请参阅：

- [MenuBar]，一个创建级联菜单项菜单栏的组件。
- [MenuAnchor]，一个定义可承载级联菜单区域的组件。

## 构造函数

### new

```dart
const RadioMenuButton({
  super.key,
  required T value,
  required T? groupValue,
  required ValueChanged<T?>? onChanged,
  bool toggleable = false,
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

创建一个 const 的 [RadioMenuButton]。

[child] 属性是必需的。

## 实例属性

### child

显示在此按钮中央的组件。

通常是使用 [Text] 组件表示的按钮标签。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.none]。

### closeOnActivate

{@macro material_ui.menu_anchor.closeOnActivate}

### enabled

无 setter
按钮是启用还是禁用。

要启用按钮，需将其 [onChanged] 属性设置为非空值。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### groupValue

一组单选按钮当前选中的值。

如果此单选按钮的 [value] 与 [groupValue] 匹配，则视为已选中。

### onChanged

用户选中此单选按钮时调用。

单选按钮会把 [value] 作为参数传给此回调。在父组件用新的 [groupValue] 重建该单选按钮之前，单选按钮实际上不会改变状态。

如果为 null，则单选按钮会显示为禁用状态。

如果此单选按钮已经处于选中状态，则不会触发所提供的回调。

传给 [onChanged] 的回调应使用 [State.setState] 方法更新父级 [StatefulWidget] 的状态，以便父组件重建；例如：

```dart
RadioMenuButton<SingingCharacter>(
  value: SingingCharacter.lafayette,
  groupValue: _character,
  onChanged: (SingingCharacter? newValue) {
    setState(() {
      _character = newValue;
    });
  },
  child: const Text('Lafayette'),
)
```

### onFocusChange

焦点变化时调用的处理函数。

当此组件的节点获得焦点时以 true 调用，失去焦点时以 false 调用。

### onHover

当指针进入或离开按钮的响应区域时调用。

如果指针已进入按钮区域，传给回调的值为 true；如果指针已离开，则为 false。

### shortcut

选中此 [MenuItemButton] 的可选快捷键。

{@macro material_ui.MenuBar.shortcuts_note}

### statesController

{@macro material_ui.inkwell.statesController}

### style

自定义此按钮的外观。

此样式中的非空属性会覆盖 [MenuItemButton.themeStyleOf] 和 [MenuItemButton.defaultStyleOf] 中对应的属性。解析为非空值的 [WidgetStateProperty] 同样会覆盖 [MenuItemButton.themeStyleOf] 和 [MenuItemButton.defaultStyleOf] 中对应的 [WidgetStateProperty]。

默认值为 null。

### toggleable

如果允许在此单选按钮已选中的情况下再次选中它以回到未确定状态，则设为 true。

要表示回到未确定状态，[onChanged] 会以 null 调用。

如果为 true，则在 [groupValue] != [value] 时选中会以 [value] 调用 [onChanged]，在 [groupValue] == [value] 时再次选中会以 null 调用。

如果为 false，则在 [groupValue] != [value] 时选中会以 [value] 调用 [onChanged]；此后只能通过选中该组中的另一个单选按钮（即更改 [groupValue] 的值）才能取消选中此单选按钮。

默认值为 false。

### trailingIcon

一个可选图标，显示在 [child] 标签之后。

### value

此单选按钮所代表的值。

如果此单选按钮的 [value] 与 [groupValue] 匹配，则视为已选中。
