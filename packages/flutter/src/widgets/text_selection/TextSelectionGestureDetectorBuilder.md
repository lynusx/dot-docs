---
title: TextSelectionGestureDetectorBuilder
slug: TextSelectionGestureDetectorBuilder-class
---

构建用于包裹 [EditableText] 的 [TextSelectionGestureDetector]。

该类为与 [EditableText] 的许多用户交互实现了合理的默认行为（详见各个手势处理方法的文档，例如 [onTapDown]、[onForcePressStart] 等）。[TextSelectionGestureDetectorBuilder] 的子类可以通过重写该类相应的处理方法来更改响应这些手势事件时执行的行为。

调用 [buildGestureDetector] 即可获得用于包裹 [EditableText] 的最终 [TextSelectionGestureDetector]。

必须为 [TextSelectionGestureDetectorBuilder] 提供一个 [TextSelectionGestureDetectorBuilderDelegate]，从中可以获取关于 [EditableText] 的信息。通常由构建该 [EditableText] 的组件的 [State] 实现该接口，然后将自身作为 [delegate] 传入。

另请参阅：

- [TextField]，使用一个子类实现 [EditableText] 特定于 Material 的手势逻辑。
- [CupertinoTextField]，使用一个子类实现 [EditableText] 特定于 Cupertino 的手势逻辑。

## 构造函数

### new

```dart
TextSelectionGestureDetectorBuilder({
  required TextSelectionGestureDetectorBuilderDelegate delegate,
})
```

创建一个 [TextSelectionGestureDetectorBuilder]。

## 实例属性

### delegate

该 [TextSelectionGestureDetectorBuilder] 的委托。

该委托为构建器提供有关文本框当前可执行哪些操作的信息。构建器据此为手势检测器添加正确的手势处理程序。

通常由构建 [EditableText] 的组件的 [State] 实现。

### editableText

无 setter
构建器将为其提供 [TextSelectionGestureDetector] 的 [EditableText] 的 [State]。

### onUserTapAlwaysCalled

无 setter
所提供的 [onUserTap] 回调应在每次点按时都被派发，还是只在非连续点按时被派发。

默认值为 false。

### renderEditable

无 setter
构建器将为其提供 [TextSelectionGestureDetector] 的 [EditableText] 的 [RenderObject]。

### shouldShowSelectionHandles

无 setter
是否显示选择控制柄。

该值基于调用 [onTapDown]、[onSecondaryTapDown]、[onDragSelectionStart] 时的信号来源。如果当前的 [onTapDown]、[onSecondaryTapDown] 或 [onDragSelectionStart] 事件是由触摸或触控笔触发的，该 getter 将返回 true。

### shouldShowSelectionToolbar

无 setter
是否显示选择工具栏。

该值基于调用 [onTapDown]、[onSecondaryTapDown]、[onDragSelectionStart] 或 [onForcePressStart] 时的信号来源。如果当前的 [onTapDown] 或 [onDragSelectionStart] 事件是由触摸或触控笔触发的，该 getter 将返回 true。对于当前的 [onSecondaryTapDown] 或 [onForcePressStart] 事件，它将始终返回 true。

## 实例方法

### buildGestureDetector

```dart
Widget buildGestureDetector({
  Key? key,
  HitTestBehavior? behavior,
  required Widget child,
})
```

返回一个配置了该构建器所提供处理程序的 [TextSelectionGestureDetector]。

[child] 或其子树中应包含一个 [EditableText]，其 key 为 [delegate] 的 [TextSelectionGestureDetectorBuilderDelegate.editableTextKey] 所提供的 [GlobalKey]。

### onDoubleTapDown

```dart
void onDoubleTapDown(TapDragDownDetails details)
```

[TextSelectionGestureDetector.onDoubleTapDown] 的处理程序。

默认情况下，如果 selectionEnabled 为真，则通过 [RenderEditable.selectWord] 选中一个单词，并在必要时显示工具栏。

另请参阅：

- [TextSelectionGestureDetector.onDoubleTapDown]，触发该回调。

### onDragSelectionEnd

```dart
void onDragSelectionEnd(TapDragEndDetails details)
```

[TextSelectionGestureDetector.onDragSelectionEnd] 的处理程序。

默认情况下，它会清理用于处理某些内置行为的状态。

另请参阅：

- [TextSelectionGestureDetector.onDragSelectionEnd]，触发该回调。

### onDragSelectionStart

```dart
void onDragSelectionStart(TapDragStartDetails details)
```

[TextSelectionGestureDetector.onDragSelectionStart] 的处理程序。

默认情况下，它会选中 [details] 中指定的文本位置。

另请参阅：

- [TextSelectionGestureDetector.onDragSelectionStart]，触发该回调。

### onDragSelectionUpdate

```dart
void onDragSelectionUpdate(TapDragUpdateDetails details)
```

[TextSelectionGestureDetector.onDragSelectionUpdate] 的处理程序。

默认情况下，它会更新提供的 details 对象中指定的选区位置。

另请参阅：

- [TextSelectionGestureDetector.onDragSelectionUpdate]，触发该回调。/lib/src/material/text_field.dart

### onForcePressEnd

```dart
void onForcePressEnd(ForcePressDetails details)
```

[TextSelectionGestureDetector.onForcePressEnd] 的处理程序。

默认情况下，它会选中 [details] 中指定范围内的单词，并在必要时显示工具栏。

该回调仅在启用了强按压时适用。

另请参阅：

- [TextSelectionGestureDetector.onForcePressEnd]，触发该回调。

### onForcePressStart

```dart
void onForcePressStart(ForcePressDetails details)
```

[TextSelectionGestureDetector.onForcePressStart] 的处理程序。

默认情况下，如果启用了选择功能，它会选中强按压位置处的单词。

该回调仅在启用了强按压时适用。

另请参阅：

- [TextSelectionGestureDetector.onForcePressStart]，触发该回调。

### onSecondaryTap

```dart
void onSecondaryTap()
```

[TextSelectionGestureDetector.onSecondaryTap] 的处理程序。

默认情况下，若可能则选中单词并显示工具栏。

### onSecondaryTapDown

```dart
void onSecondaryTapDown(TapDownDetails details)
```

[TextSelectionGestureDetector.onSecondaryTapDown] 的处理程序。

另请参阅：

- [TextSelectionGestureDetector.onSecondaryTapDown]，触发该回调。
- [onSecondaryTap]，通常在此回调之后调用。

### onSingleLongTapCancel

```dart
void onSingleLongTapCancel()
```

[TextSelectionGestureDetector.onSingleLongTapCancel] 的处理程序。

默认情况下，它会在必要时隐藏放大镜和浮动光标。

另请参阅：

- [TextSelectionGestureDetector.onSingleLongTapCancel]，触发该回调。

### onSingleLongTapEnd

```dart
void onSingleLongTapEnd(LongPressEndDetails details)
```

[TextSelectionGestureDetector.onSingleLongTapEnd] 的处理程序。

默认情况下，它会在必要时显示工具栏。

另请参阅：

- [TextSelectionGestureDetector.onSingleLongTapEnd]，触发该回调。

### onSingleLongTapMoveUpdate

```dart
void onSingleLongTapMoveUpdate(LongPressMoveUpdateDetails details)
```

[TextSelectionGestureDetector.onSingleLongTapMoveUpdate] 的处理程序。

默认情况下，如果启用了选择功能，它会更新 [details] 中指定的选区位置。

另请参阅：

- [TextSelectionGestureDetector.onSingleLongTapMoveUpdate]，触发该回调。

### onSingleLongTapStart

```dart
void onSingleLongTapStart(LongPressStartDetails details)
```

[TextSelectionGestureDetector.onSingleLongTapStart] 的处理程序。

默认情况下，如果启用了选择功能，它会选中 [details] 中指定的文本位置。

另请参阅：

- [TextSelectionGestureDetector.onSingleLongTapStart]，触发该回调。

### onSingleTapCancel

```dart
void onSingleTapCancel()
```

[TextSelectionGestureDetector.onSingleTapCancel] 的处理程序。

默认情况下，它仅作为占位符，以便子类重写。

另请参阅：

- [TextSelectionGestureDetector.onSingleTapCancel]，触发该回调。

### onSingleTapUp

```dart
void onSingleTapUp(TapDragUpDetails details)
```

[TextSelectionGestureDetector.onSingleTapUp] 的处理程序。

默认情况下，如果启用了选择功能，它会选中单词边界。

另请参阅：

- [TextSelectionGestureDetector.onSingleTapUp]，触发该回调。

### onTapDown

```dart
void onTapDown(TapDragDownDetails details)
```

[TextSelectionGestureDetector.onTapDown] 的处理程序。

默认情况下，它会将点按转发给 [RenderEditable.handleTapDown]，并在该次点按是由手指或触控笔发起时，将 [shouldShowSelectionToolbar] 设为 true。

另请参阅：

- [TextSelectionGestureDetector.onTapDown]，触发该回调。

### onTapTrackReset

```dart
void onTapTrackReset()
```

[TextSelectionGestureDetector.onTapTrackReset] 的处理程序。

另请参阅：

- [TextSelectionGestureDetector.onTapTrackReset]，触发该回调。

### onTapTrackStart

```dart
void onTapTrackStart()
```

[TextSelectionGestureDetector.onTapTrackStart] 的处理程序。

另请参阅：

- [TextSelectionGestureDetector.onTapTrackStart]，触发该回调。

### onTripleTapDown

```dart
void onTripleTapDown(TapDragDownDetails details)
```

[TextSelectionGestureDetector.onTripleTapDown] 的处理程序。

默认情况下，如果 [TextSelectionGestureDetectorBuilderDelegate.selectionEnabled] 为真，它会选中一个段落，并在必要时显示工具栏。

另请参阅：

- [TextSelectionGestureDetector.onTripleTapDown]，触发该回调。

### onUserTap

```dart
void onUserTap()
```

[TextSelectionGestureDetector.onUserTap] 的处理程序。

默认情况下，它仅作为占位符，以便子类重写。

另请参阅：

- [TextSelectionGestureDetector.onUserTap]，触发该回调。
- [TextSelectionGestureDetector.onUserTapAlwaysCalled]，控制该回调是否仅在一系列点按中的第一次点按时调用。
