---
title: CupertinoAlertDialog
slug: CupertinoAlertDialog-class
---

An iOS-style alert dialog.

Learn more about [CupertinoAlertDialog] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=75CsnyRXf5I).

An alert dialog informs the user about situations that require acknowledgment. An alert dialog has an optional title, optional content, and an optional list of actions. The title is displayed above the content and the actions are displayed below the content.

This dialog styles its title and content (typically a message) to match the standard iOS title and message dialog text style. These default styles can be overridden by explicitly defining [TextStyle]s for [Text] widgets that are part of the title or content.

To display action buttons that look like standard iOS dialog buttons, provide [CupertinoDialogAction]s for the [actions] given to this dialog.

Typically passed as the child widget to [showDialog], which displays the dialog.

<callout-box>

This sample shows how to use a [CupertinoAlertDialog]. The [CupertinoAlertDialog] shows an alert with a set of two choices when [CupertinoButton] is pressed.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/dialog/cupertino_alert_dialog.0.dart#body}

</callout-box>

See also:

- [CupertinoPopupSurface], which is a generic iOS-style popup surface that holds arbitrary content to create custom popups.
- [CupertinoDialogAction], which is an iOS-style dialog button.
- [AlertDialog], a Material Design alert dialog.
- <https://developer.apple.com/design/human-interface-guidelines/alerts/>

## 构造函数

### new

```dart
const CupertinoAlertDialog({
  super.key,
  Widget? title,
  Widget? content,
  List<Widget> actions = const <Widget>[],
  ScrollController? scrollController,
  ScrollController? actionScrollController,
  Duration insetAnimationDuration = const Duration(milliseconds: 100),
  Curve insetAnimationCurve = Curves.decelerate,
})
```

Creates an iOS-style alert dialog.

## 实例属性

### actionScrollController

A scroll controller that can be used to control the scrolling of the actions in the dialog.

Defaults to null, which means the [CupertinoDialogAction] will create an action scroll controller internally.

See also:

- [scrollController], which can be used for controlling the [content] section when it is long.

### actions

The (optional) set of actions that are displayed at the bottom of the dialog.

Typically this is a list of [CupertinoDialogAction] widgets.

### content

The (optional) content of the dialog is displayed in the center of the dialog in a lighter font.

Typically a [Text] widget.

### insetAnimationCurve

{@template cupertino_ui.dialog.insetAnimationCurve}
The curve to use for the animation shown when the system keyboard intrudes into the space that the dialog is placed in.

Defaults to [Curves.decelerate].
{@endtemplate}

### insetAnimationDuration

{@template cupertino_ui.dialog.insetAnimationDuration}
The duration of the animation to show when the system keyboard intrudes into the space that the dialog is placed in.

Defaults to 100 milliseconds when [Dialog] is used, and [Duration.zero] when [Dialog.fullscreen] is used.
{@endtemplate}

### scrollController

A scroll controller that can be used to control the scrolling of the [content] in the dialog.

Defaults to null, which means the [CupertinoDialogAction] will create a scroll controller internally.

See also:

- [actionScrollController], which can be used for controlling the actions section when there are many actions.

### title

The (optional) title of the dialog is displayed in a large font at the top of the dialog.

Typically a [Text] widget.
