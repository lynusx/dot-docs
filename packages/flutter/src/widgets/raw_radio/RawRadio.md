---
title: RawRadio
slug: RawRadio-class
---

提供基础 radio 功能的 Radio 按钮。

提供 `builder` 来绘制 radio 的 UI。

{@macro flutter.widgets.ToggleableStateMixin.buildToggleableWithChild}

该组件允许在多个互斥的值之间进行选择。当分组中的某个 radio 按钮被选中时，分组中的其他 radio 按钮就不再处于选中状态。这些值的类型为 `T`，即该 radio 类的类型参数。通常会使用枚举来实现这一目的。

{@macro flutter.widget.RawRadio.groupValue}

如果 [enabled] 为 false，该 radio 将不可交互。

另请参阅：

- [Radio]：使用本组件构建 Material 风格的 radio 按钮。
- [CupertinoRadio]：使用本组件构建 Cupertino 风格的 radio 按钮。

## 构造函数

### new

```dart
const RawRadio({
  Key? key,
  required T value,
  required WidgetStateProperty<MouseCursor> mouseCursor,
  required bool toggleable,
  required FocusNode focusNode,
  required bool autofocus,
  required RadioGroupRegistry<T>? groupRegistry,
  required bool enabled,
  required RadioBuilder builder,
})
```

创建一个 radio 按钮。

如果 [enabled] 为 true，则 [groupRegistry] 不能为 null。

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### builder

radio 按钮外观的构建器。

使用输入的 `state` 来判断该 radio 的当前状态。

{@macro flutter.widgets.ToggleableStateMixin.buildToggleableWithChild}

### enabled

该组件是否启用。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### groupRegistry

{@template flutter.widget.RawRadio.groupRegistry}
该 radio 所注册的 registry。
{@endtemplate}

{@template flutter.widget.RawRadio.groupValue}
该 radio 依赖 [groupRegistry] 维护选中状态。如果与 [RadioGroup] 组件配合使用，请用 [RadioGroup.maybeOf] 从 context 中获取该分组的 registry。
{@endtemplate}

### mouseCursor

{@template flutter.widget.RawRadio.mouseCursor}
鼠标指针进入或悬停在该组件上时所使用的光标样式。

如果 [mouseCursor] 是 [WidgetStateMouseCursor]，会使用 [WidgetStateProperty.resolve] 来处理以下 [WidgetState]：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

### toggleable

{@template flutter.widget.RawRadio.toggleable}
如果设为 true，该 radio 按钮在被选中后再次被选中时，允许回到不确定（indeterminate）状态。

要表示回到不确定状态，组件树上层 [RadioGroup] 的 [RadioGroup.onChanged] 会以 null 被调用。

如果为 true，在 [RadioGroup.groupValue] != [value] 时选中该项，会以 [value] 调用 [RadioGroup.onChanged]；而在 [RadioGroup.groupValue] == [value] 时再次选中该项，则会以 null 调用 [RadioGroup.onChanged]。

如果为 false，在 [RadioGroup.groupValue] != [value] 时选中该项，会以 [value] 调用 [RadioGroup.onChanged]；此时只能通过选中分组中的另一个 radio 按钮（即改变 [RadioGroup.groupValue] 的值）才能取消选中该 radio 按钮。

默认值为 false。
{@endtemplate}

### value

{@template flutter.widget.RawRadio.value}
该 radio 按钮所代表的值。
{@endtemplate}
