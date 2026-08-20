---
title: CupertinoActionSheet
slug: CupertinoActionSheet-class
---

An iOS-style action sheet.

Learn more about [CupertinoActionSheet] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=U-ao8p4A82k).

An action sheet is a specific style of alert that presents the user with a set of two or more choices related to the current context. An action sheet can have a title, an additional message, and a list of actions. The title is displayed above the message and the actions are displayed below this content.

This action sheet styles its title and message to match standard iOS action sheet title and message text style.

To display action buttons that look like standard iOS action sheet buttons, provide [CupertinoActionSheetAction]s for the [actions] given to this action sheet.

To include a iOS-style cancel button separate from the other buttons, provide an [CupertinoActionSheetAction] for the [cancelButton] given to this action sheet.

An action sheet is typically passed as the child widget to [showCupertinoModalPopup], which displays the action sheet by sliding it up from the bottom of the screen.

<callout-box>

This sample shows how to use a [CupertinoActionSheet]. The [CupertinoActionSheet] shows a modal popup that slides in from the bottom when [CupertinoButton] is pressed.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/dialog/cupertino_action_sheet.0.dart#body}

</callout-box>

See also:

- [CupertinoActionSheetAction], which is an iOS-style action sheet button.
- <https://developer.apple.com/design/human-interface-guidelines/ios/views/action-sheets/>

## 构造函数

### new

```dart
const CupertinoActionSheet({
  super.key,
  Widget? title,
  Widget? message,
  List<Widget>? actions,
  ScrollController? messageScrollController,
  ScrollController? actionScrollController,
  Widget? cancelButton,
})
```

Creates an iOS-style action sheet.

An action sheet must have a non-null value for at least one of the following arguments: [actions], [title], [message], or [cancelButton].

Generally, action sheets are used to give the user a choice between two or more choices for the current context.

## 实例属性

### actionScrollController

A scroll controller that can be used to control the scrolling of the [actions] in the action sheet.

Defaults to null, which means the [CupertinoActionSheet] will create an action scroll controller internally.

### actions

The set of actions that are displayed for the user to select.

This must be a list of [CupertinoActionSheetAction] widgets.

### cancelButton

The optional cancel button that is grouped separately from the other actions.

This must be a [CupertinoActionSheetAction] widget.

### message

An optional descriptive message that provides more details about the reason for the alert.

Typically a [Text] widget.

### messageScrollController

A scroll controller that can be used to control the scrolling of the [message] in the action sheet.

Defaults to null, which means the [CupertinoActionSheet] will create a scroll controller internally.

### title

An optional title of the action sheet. When the [message] is non-null, the font of the [title] is bold.

Typically a [Text] widget.
