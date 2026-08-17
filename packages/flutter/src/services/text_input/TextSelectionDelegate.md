---
title: TextSelectionDelegate
slug: TextSelectionDelegate-mixin
---

用于操纵选区的一个 mixin，供工具栏或快捷键使用。

## 实例属性

### copyEnabled

无设置器（setter）
是否启用复制。

### cutEnabled

无设置器（setter）
是否启用剪切。

### liveTextInputEnabled

无设置器（setter）
是否启用实时文本（Live Text）输入。

另请参阅：

- [LiveText]，可从中获取实时文本输入的可用性。
- [LiveTextInputStatusNotifier]，可从中监听实时文本的状态。

### lookUpEnabled

无设置器（setter）
是否启用查询。

### pasteEnabled

无设置器（setter）
是否启用粘贴。

### searchWebEnabled

无设置器（setter）
是否启用网页搜索。

### selectAllEnabled

无设置器（setter）
是否启用全选。

### shareEnabled

无设置器（setter）
是否启用分享。

### textEditingValue

无设置器（setter）
获取当前的文本输入。

## 实例方法

### bringIntoView

```dart
void bringIntoView(TextPosition position)
```

将给定的 [TextPosition] 带入文本输入的可见区域。

### copySelection

```dart
void copySelection(SelectionChangedCause cause)
```

将当前选区复制到 [Clipboard]。

如果 [cause] 为 [SelectionChangedCause.toolbar]，将调用把选区带入可见区域的 [bringIntoView]，并隐藏工具栏。

### cutSelection

```dart
void cutSelection(SelectionChangedCause cause)
```

将当前选区剪切到 [Clipboard]。

当且仅当 [cause] 为 [SelectionChangedCause.toolbar] 时，工具栏会被隐藏，并将当前选区滚动到可见区域。

### hideToolbar

```dart
void hideToolbar([bool hideHandles = true])
```

隐藏文本选择工具栏。

默认情况下 hideHandles 为 true，工具栏会连同其手柄（handle）一起隐藏。如果将 hideHandles 设为 false，则工具栏会被隐藏，但手柄会保留。

### pasteText

```dart
Future<void> pasteText(SelectionChangedCause cause)
```

从 [Clipboard] 粘贴文本。

如果当前存在选区，该选区将被替换。

当且仅当 [cause] 为 [SelectionChangedCause.toolbar] 时，工具栏会被隐藏，并将当前选区滚动到可见区域。

### selectAll

```dart
void selectAll(SelectionChangedCause cause)
```

将当前选区设置为包含整个文本值。

当且仅当 [cause] 为 [SelectionChangedCause.toolbar] 时，选区会被滚动到可见区域。

### userUpdateTextEditingValue

```dart
void userUpdateTextEditingValue(
  TextEditingValue value,
  SelectionChangedCause cause,
)
```

表示用户已请求委托对象（delegate）将其当前文本编辑状态替换为 [value]。

新的 [value] 会被视为用户输入，因此可能会被应用输入格式化处理。

另请参阅：

- [EditableTextState.userUpdateTextEditingValue]：一个在更新文本编辑状态之前，会对指定的 [value] 应用额外预处理的实现。
