---
title: TextSelectionControls
slug: TextSelectionControls-class
---

用于构建选择 UI 的接口，需要由工具栏组件的实现者提供。

该类的部分内容（包括 [buildToolbar]）已被弃用，取而代之的是 [EditableText.contextMenuBuilder]，它现在是自定义上下文菜单的首选方式。

## 与 [EditableText.contextMenuBuilder] 搭配使用

为了在弃用过渡期间保持向后兼容，当 [EditableText.selectionControls] 被设置为一个未混入 [TextSelectionHandleControls] 的对象时，[EditableText.contextMenuBuilder] 会被忽略，转而使用已弃用的 [buildToolbar]。

要将代码从 [buildToolbar] 迁移到首选的 [EditableText.contextMenuBuilder]（同时仍保留使用 [buildHandle]），需要在将任何工具栏代码迁移到传给 [EditableText.contextMenuBuilder] 的回调时，在 [TextSelectionControls] 子类中混入 [TextSelectionHandleControls]。

在适当的时候，[buildToolbar] 将被移除，届时该 mixin 也不再需要——它目前的作用是向框架标记代码已完成迁移，不再期望 [buildToolbar] 被调用。

更多信息见 <https://docs.flutter.dev/release/breaking-changes/context-menus>。

另请参阅：

- [SelectionArea]，根据当前平台选择合适的文本选择控件。

## 实例方法

### buildHandle

```dart
Widget buildHandle(
  BuildContext context,
  TextSelectionHandleType type,
  double textLineHeight, [
  VoidCallback? onTap,
])
```

构建给定 `type` 的选择控制柄。

该组件的左上角位于选择位置的底部。

如果允许此类交互，在控制柄被点按时应调用传入的 [onTap]。作为反例，iOS 上默认的选择控制柄 [cupertinoTextSelectionControls] 完全不调用 [onTap]，因为它的控制柄本就不是设计用来点按的。

### buildToolbar

```dart
Widget buildToolbar(
  BuildContext context,
  Rect globalEditableRegion,
  double textLineHeight,
  Offset selectionMidpoint,
  List<TextSelectionPoint> endpoints,
  TextSelectionDelegate delegate,
  ValueListenable<ClipboardStatus>? clipboardStatus,
  Offset? lastSecondaryTapDownPosition,
)
```

在文本选区附近构建一个工具栏。

通常显示用于复制和粘贴文本的按钮。

[globalEditableRegion] 参数是全局坐标系下 TextField 的大小，单位为逻辑像素。

[textLineHeight] 参数是正在为其构建工具栏的 [RenderEditable] 的 [RenderEditable.preferredLineHeight]。

[selectionMidpoint] 参数是工具栏的一个通用的中点计算参数。更详细的位置信息可以根据 [endpoints] 参数计算得出。

### canCopy

```dart
bool canCopy(TextSelectionDelegate delegate)
```

由给定 `delegate` 管理的文本框的当前选区是否可以复制到 [Clipboard]。

默认情况下，如果文本框中未选中任何内容，则返回 false。

子类可以据此判断是否要向用户提供复制功能。

### canCut

```dart
bool canCut(TextSelectionDelegate delegate)
```

由给定 `delegate` 管理的文本框的当前选区是否可以从文本框中移除并放入 [Clipboard]。

默认情况下，如果文本框中未选中任何内容，则返回 false。

子类可以据此判断是否要向用户提供剪切功能。

### canPaste

```dart
bool canPaste(TextSelectionDelegate delegate)
```

由给定 `delegate` 管理的文本框是否支持从剪贴板粘贴。

子类可以据此判断是否要向用户提供粘贴功能。

此方法不考虑剪贴板的具体内容。例如，子类可能希望在剪贴板包含空字符串时禁止粘贴。

### canSelectAll

```dart
bool canSelectAll(TextSelectionDelegate delegate)
```

由给定 `delegate` 管理的文本框的当前选区是否可以扩展到包含文本框的全部内容。

子类可以据此判断是否要向用户提供全选功能。

### getHandleAnchor

```dart
Offset getHandleAnchor(
  TextSelectionHandleType type,
  double textLineHeight,
)
```

获取控制柄相对于自身的锚点。锚点是与文本中特定位置对齐的点，控制柄通常在视觉上“指向”该位置。

### getHandleSize

```dart
Size getHandleSize(double textLineHeight)
```

返回选择控制柄的大小。

### handleCopy

```dart
void handleCopy(TextSelectionDelegate delegate)
```

调用 [TextSelectionDelegate.copySelection] 来复制当前选区。

当用户激活子类的复制交互时，由子类调用此方法。

### handleCut

```dart
void handleCut(TextSelectionDelegate delegate)
```

调用 [TextSelectionDelegate.cutSelection] 来剪切当前选区。

当用户激活子类的剪切交互时，由子类调用此方法。

### handlePaste

```dart
Future<void> handlePaste(TextSelectionDelegate delegate)
```

调用 [TextSelectionDelegate.pasteText] 来粘贴文本。

当用户激活子类的粘贴交互时，由子类调用此方法。

由于与剪贴板的交互是异步的，此函数也是异步的。按目前的实现方式，此 API 可能存在竞态条件。

### handleSelectAll

```dart
void handleSelectAll(TextSelectionDelegate delegate)
```

调用 [TextSelectionDelegate.selectAll]，将当前选区设置为包含整个文本值。

不会隐藏工具栏。

当用户激活子类的全选交互时，由子类调用此方法。
