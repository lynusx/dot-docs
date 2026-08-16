---
title: FormField
slug: FormField-class
---

一个单一的表单字段。

此组件维护该表单字段的当前状态，从而使更新和校验错误能在 UI 中可视化地反映出来。

在 [Form] 内使用时，可以调用 [FormState] 上的方法来整体查询或操作表单数据。例如，调用 [FormState.save] 会依次调用每个 [FormField] 的 [onSaved] 回调。

如果想获取 [FormField] 的当前状态（例如希望一个表单字段依赖于另一个），可以为其配一个 [GlobalKey]。

不要求一定要有 [Form] 祖先。[Form] 使人可以一次性保存、重置或校验多个字段。若要在没有 [Form] 的情况下使用，可以向构造函数传入一个 [GlobalKey]，并使用 [GlobalKey.currentState] 来保存或重置该表单字段。

另请参阅：

- [Form]，聚合各个表单字段的组件。
- [TextField]，一种常用于输入文本的表单字段。

## 构造函数

### new

```dart
const FormField({
  Key? key,
  required FormFieldBuilder<T> builder,
  FormFieldSetter<T>? onSaved,
  VoidCallback? onReset,
  String? forceErrorText,
  FormFieldValidator<T>? validator,
  FormFieldErrorBuilder? errorBuilder,
  T? initialValue,
  bool enabled = true,
  AutovalidateMode? autovalidateMode,
  String? restorationId,
})
```

创建一个单一的表单字段。

## 实例属性

### autovalidateMode

用于启用/禁用此表单字段的自动校验，并更新其错误文本。

{@template flutter.widgets.FormField.autovalidateMode}
如果为 [AutovalidateMode.onUserInteraction]，此 FormField 只会在其内容发生变化后自动校验；如果为 [AutovalidateMode.always]，即使没有用户交互也会自动校验；如果为 [AutovalidateMode.disabled]，则会禁用自动校验。

默认为 [AutovalidateMode.disabled]。
{@endtemplate}

### builder

返回代表此表单字段的组件的函数。

会将该字段的表单字段状态作为输入传入，其中包含该字段的当前值和校验状态。

### enabled

该表单是否能够接收用户输入。

默认为 true。如果 [autovalidateMode] 不是 [AutovalidateMode.disabled]，该字段会被自动校验。同样地，如果此字段为 false，则无论 [autovalidateMode] 如何设置，该组件都不会被校验。

### errorBuilder

返回代表要显示的错误的组件的函数。

会将表单字段校验器返回的错误字符串作为输入传入。产生的组件会被传给 [InputDecoration.error]。

如果为 null，校验器错误字符串会被传给 [InputDecoration.errorText]。

### forceErrorText

一个可选属性，通过直接设置 [FormFieldState.errorText] 属性（而不运行校验函数）来强制 [FormFieldState] 进入错误状态。

提供 [forceErrorText] 属性后，[FormFieldState.errorText] 会被设为提供的值，导致该表单字段被视为无效，并显示指定的错误消息。

当提供了 [validator] 时，[forceErrorText] 会覆盖它返回的任何错误。除非 [forceErrorText] 为 null，否则不会调用 [validator]。

另请参阅：

- [InputDecoration.errorText]，用于在文本字段的装饰中显示错误消息而不影响字段状态。当 [forceErrorText] 不为 null 时，它会覆盖 [InputDecoration.errorText] 的值。

### initialValue

用于初始化表单字段的可选值，否则为 null。

`initialValue` 在两种情况下会影响表单字段的状态：1. 表单字段首次构建时，`initialValue` 决定该字段的初始状态。2. 当调用 [FormFieldState.reset]（无论是直接调用，还是通过调用 [FormFieldState.reset]）时，该表单字段会被重置为此 `initialValue`。

### onReset

当表单字段通过 [FormFieldState.reset] 被重置时要调用的可选方法。

### onSaved

当表单通过 [FormState.save] 被保存时，用最终值调用的可选方法。

### restorationId

用于保存和恢复表单字段状态的 restoration ID。

将 restoration ID 设为非空值会影响表单字段校验是否会被持久化。

此组件的状态会保存在使用所提供 restoration ID 从周围 [RestorationScope] 获取的 [RestorationBucket] 中。

另请参阅：

- [RestorationManager]，解释了 Flutter 中状态恢复的工作原理。

### validator

一个用于校验输入的可选方法。如果输入无效，返回要显示的错误字符串；否则返回 null。

返回值会通过 [FormFieldState.errorText] 属性暴露出来。[TextFormField] 会用它来覆盖 [InputDecoration.errorText] 的值。

如果字段上没有设置其他子文本装饰，在错误状态和正常状态之间切换可能导致 [TextFormField] 的高度发生变化。要创建一个无论是否显示错误、高度都固定的字段，可以将 [TextFormField] 包裹在像 [SizedBox] 这样的固定高度父组件中，或者将 [InputDecoration.helperText] 参数设为一个空格。
