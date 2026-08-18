---
title: CupertinoTextSelectionToolbarButton
slug: CupertinoTextSelectionToolbarButton-class
---

A button in the style of the iOS text selection toolbar buttons.

## 构造函数

### new

```dart
const CupertinoTextSelectionToolbarButton({
  Key? key,
  VoidCallback? onPressed,
  required Widget? child,
})
```

Create an instance of [CupertinoTextSelectionToolbarButton].

### buttonItem

```dart
CupertinoTextSelectionToolbarButton.buttonItem({
  Key? key,
  required ContextMenuButtonItem? buttonItem,
})
```

Create an instance of [CupertinoTextSelectionToolbarButton] from the given [ContextMenuButtonItem].

### text

```dart
const CupertinoTextSelectionToolbarButton.text({
  Key? key,
  VoidCallback? onPressed,
  required String? text,
})
```

Create an instance of [CupertinoTextSelectionToolbarButton] whose child is a [Text] widget styled like the default iOS text selection toolbar button.

## 静态方法

### getButtonLabel

```dart
String getButtonLabel(
  BuildContext context,
  ContextMenuButtonItem buttonItem,
)
```

Returns the default button label String for the button of the given [ContextMenuButtonItem]'s [ContextMenuButtonType].

## 实例属性

### buttonItem

{@template flutter.cupertino.CupertinoTextSelectionToolbarButton.onPressed}
The buttonItem used to generate the button when using [CupertinoTextSelectionToolbarButton.buttonItem].
{@endtemplate}

### child

{@template flutter.cupertino.CupertinoTextSelectionToolbarButton.child}
The child of this button.

Usually a [Text] or an [Icon].
{@endtemplate}

### onPressed

{@template flutter.cupertino.CupertinoTextSelectionToolbarButton.onPressed}
Called when this button is pressed.
{@endtemplate}

### text

{@template flutter.cupertino.CupertinoTextSelectionToolbarButton.text}
The text used in the button's label when using [CupertinoTextSelectionToolbarButton.text].
{@endtemplate}
