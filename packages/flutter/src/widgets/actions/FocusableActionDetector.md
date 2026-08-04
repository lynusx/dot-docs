---
title: FocusableActionDetector
slug: FocusableActionDetector-class
---

A widget that combines the functionality of [Actions], [Shortcuts], [MouseRegion] and a [Focus] widget to create a detector that defines actions and key bindings, and provides callbacks for handling focus and hover highlights.

{@youtube 560 315 https://www.youtube.com/watch?v=R84AGg0lKs8}

This widget can be used to give a control the required detection modes for focus and hover handling. It is most often used when authoring a new control widget, and the new control should be enabled for keyboard traversal and activation.

{@tool dartpad}
This example shows how keyboard interaction can be added to a custom control that changes color when hovered and focused, and can toggle a light when activated, either by touch or by hitting the `X` key on the keyboard when the "And Me" button has the keyboard focus (be sure to use TAB to move the focus to the "And Me" button before trying it out).

This example defines its own key binding for the `X` key, but in this case, there is also a default key binding for [ActivateAction] in the default key bindings created by [WidgetsApp] (the parent for [MaterialApp], and [CupertinoApp]), so the `ENTER` key will also activate the buttons.

** See code in examples/api/lib/widgets/actions/focusable_action_detector.0.dart **
{@end-tool}

This widget doesn't have any visual representation, it is just a detector that provides focus and hover capabilities.

It hosts its own [FocusNode] or uses [focusNode], if given.

## 构造函数

### new

```dart
const FocusableActionDetector({
  Key? key,
  bool enabled = true,
  FocusNode? focusNode,
  bool autofocus = false,
  bool descendantsAreFocusable = true,
  bool descendantsAreTraversable = true,
  Map<ShortcutActivator, Intent>? shortcuts,
  Map<Type, Action<Intent>>? actions,
  ValueChanged<bool>? onShowFocusHighlight,
  ValueChanged<bool>? onShowHoverHighlight,
  ValueChanged<bool>? onFocusChange,
  MouseCursor mouseCursor = MouseCursor.defer,
  bool includeFocusSemantics = true,
  required Widget child,
})
```

Create a const [FocusableActionDetector].

## 实例属性

### actions
{@macro flutter.widgets.actions.actions}

### autofocus
{@macro flutter.widgets.Focus.autofocus}

### child
The child widget for this [FocusableActionDetector] widget.

{@macro flutter.widgets.ProxyWidget.child}

### descendantsAreFocusable
{@macro flutter.widgets.Focus.descendantsAreFocusable}

### descendantsAreTraversable
{@macro flutter.widgets.Focus.descendantsAreTraversable}

### enabled
Is this widget enabled or not.

If disabled, will not send any notifications needed to update highlight or focus state, and will not define or respond to any actions or shortcuts.

When disabled, adds [Focus] to the widget tree, but sets [Focus.canRequestFocus] to false.

### focusNode
{@macro flutter.widgets.Focus.focusNode}

### includeFocusSemantics
Whether to include semantics from [Focus].

Defaults to true.

### mouseCursor
The cursor for a mouse pointer when it enters or is hovering over the widget.

The [mouseCursor] defaults to [MouseCursor.defer], deferring the choice of cursor to the next region behind it in hit-test order.

### onFocusChange
A function that will be called when the focus changes.

Called with true if the [focusNode] has primary focus.

### onShowFocusHighlight
A function that will be called when the focus highlight should be shown or hidden.

This method is not triggered at the unmount of the widget.

### onShowHoverHighlight
A function that will be called when the hover highlight should be shown or hidden.

This method is not triggered at the unmount of the widget.

### shortcuts
{@macro flutter.widgets.shortcuts.shortcuts}

