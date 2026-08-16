---
title: TextEditingController
slug: TextEditingController-class
---

一个可编辑文本字段的控制器。

每当用户修改与某个 [TextEditingController] 关联的文本字段时，该文本字段会更新 [value]，且控制器会通知其监听器。监听器随后可以读取 [text] 和 [selection] 属性，来了解用户输入了什么，或选区是如何更新的。

同样地，如果你修改了 [text] 或 [selection] 属性，文本字段会收到通知并做出相应的自我更新。

[TextEditingController] 也可用于为文本字段提供初始值。如果使用一个已经具有 [text] 的控制器来构建文本字段，该文本字段会将该文本作为其初始值。

可以在添加到该控制器的监听器内部更新该控制器的 [value]（以及 [text] 和 [selection]）。需要注意避免无限循环，因为监听器自身在其内部所做的更改也会触发对自身的通知。在监听器内部修改组字范围（composing region）还可能与某些输入法产生不良交互。例如，如果组字范围被以编程方式修改，Gboard 会尝试恢复文本的组字范围，从而在框架与输入法之间形成无限循环的通信。对于随输入即时修改文本的场景，建议改用 [TextInputFormatter]。

如果 [text] 和 [selection] 属性都需要更改，请改为设置控制器的 [value]。设置 [text] 会清除选区和组字范围。

不再需要 [TextEditingController] 时请记得调用 [dispose]，这能确保释放该对象所使用的任何资源。

{@tool dartpad}
此示例创建了一个带有 [TextEditingController] 的 [TextField]，该控制器的更改监听器会强制将输入的文本转为小写，并使光标始终保持在输入内容的末尾。

** See code in examples/api/lib/widgets/editable_text/text_editing_controller.0.dart **
{@end-tool}

另请参阅：

- [TextField]，一个可以用 [TextEditingController] 控制的 Material Design 文本字段。
- [EditableText]，一个可以用 [TextEditingController] 控制的原始可编辑文本区域。
- 在我们的[实用手册（cookbook）教程](https://docs.flutter.dev/cookbook/forms/text-field-changes#2-use-a-texteditingcontroller)中了解如何使用 [TextEditingController]。

## 构造函数

### new

```dart
TextEditingController({String? text})
```

创建一个用于可编辑文本字段的控制器，且没有初始选区。

该构造函数会将 null 的 [text] 参数视为空字符串处理。

初始选区为 `TextSelection.collapsed(offset: -1)`，表示完全没有选区（此时 [TextSelection.isValid] 为 false）。当使用选区无效的控制器构建文本字段时，该文本字段获得焦点时会更新选区（选区会变为定位在文本末尾的空选区）。

建议使用 [TextEditingController.fromValue] 同时初始化文本和选区。

{@tool dartpad}
此示例创建了一个带有 [TextEditingController] 的 [TextField]，其初始选区为空（已收缩）且位于文本开头（偏移量为 0）。

** See code in examples/api/lib/widgets/editable_text/text_editing_controller.1.dart **
{@end-tool}

### fromValue

```dart
TextEditingController.fromValue(TextEditingValue? value)
```

根据初始的 [TextEditingValue] 创建一个用于可编辑文本字段的控制器。

该构造函数会将 null 的 [value] 参数视为 [TextEditingValue.empty] 处理。

## 实例属性

### selection

无 setter
[text] 内当前选中的范围。

如果选区已收缩，此属性给出的是光标在文本中的偏移量。

### selection

设置此值会通知该 [TextEditingController] 的所有监听器需要更新（会调用 [notifyListeners]）。因此，该值应仅在帧与帧之间设置，例如响应用户操作时，而不应在构建、布局或绘制阶段设置。

可以在添加到该 [TextEditingController] 的监听器中设置此属性；但不应在单独的语句中同时设置 [text]。要同时更改 [text] 和 [selection]，请更改控制器的 [value]。

如果新的选区超出组字范围，组字范围会被清除。

### text

无 setter
用户正在编辑的当前字符串。

### text

将当前 [text] 更新为给定的 `newText`，并移除该控制器所持有的现有选区和组字范围。

此 setter 通常仅在测试中使用，因为它会重置光标位置和组字状态。对于生产代码，**建议改用 [value] setter 来更新 [text] 值**，并为新的 [text] 指定合理的选区范围。

设置此值会通知该 [TextEditingController] 的所有监听器需要更新（会调用 [notifyListeners]）。因此，该值应仅在帧与帧之间设置，例如响应用户操作时，而不应在构建、布局或绘制阶段设置。可以在添加到该 [TextEditingController] 的监听器中设置此属性。

## 实例方法

### buildTextSpan

```dart
TextSpan buildTextSpan({
  required BuildContext context,
  TextStyle? style,
  required bool withComposing,
})
```

根据当前编辑值构建 [TextSpan]。

默认情况下会使组字范围内的文本呈现为带下划线的样式。子类可以重写此方法以自定义文本外观。

### clear

```dart
void clear()
```

将 [value] 设为空。

调用此函数后，[text] 将变为空字符串，选区将收缩到偏移量为零的位置。

调用此方法会通知该 [TextEditingController] 的所有监听器需要更新（会调用 [notifyListeners]）。因此，该方法应仅在帧与帧之间调用，例如响应用户操作时，而不应在构建、布局或绘制阶段调用。

### clearComposing

```dart
void clearComposing()
```

将组字范围设为空范围。

组字范围是仍在被组字（composing）的文本范围。调用此函数表示用户已完成该范围的组字。

调用此方法会通知该 [TextEditingController] 的所有监听器需要更新（会调用 [notifyListeners]）。因此，该方法应仅在帧与帧之间调用，例如响应用户操作时，而不应在构建、布局或绘制阶段调用。
</content>
