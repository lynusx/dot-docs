---
title: ActionIconTheme
slug: ActionIconTheme-class
---

An inherited widget that overrides the default icon of [BackButtonIcon], [CloseButtonIcon], [DrawerButtonIcon], and [EndDrawerButtonIcon] in this widget's subtree.

{@tool dartpad}
This example shows how to define custom builders for drawer and back buttons.

** See code in examples/api/lib/material/action_buttons/action_icon_theme.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const ActionIconTheme({
  Key? key,
  required ActionIconThemeData data,
  required Widget child,
})
```

Creates a theme that overrides the default icon of [BackButtonIcon], [CloseButtonIcon], [DrawerButtonIcon], and [EndDrawerButtonIcon] in this widget's subtree.

## 静态方法

### of

```dart
ActionIconThemeData? of(BuildContext context)
```

Retrieves the [ActionIconThemeData] from the closest ancestor [ActionIconTheme] widget.

If there is no enclosing [ActionIconTheme] widget, then [ThemeData.actionIconTheme] is used.

Typical usage is as follows:

```dart
ActionIconThemeData? theme = ActionIconTheme.of(context);
```

## 实例属性

### data

Specifies the default icon overrides for descendant [BackButtonIcon], [CloseButtonIcon], [DrawerButtonIcon], and [EndDrawerButtonIcon] widgets.
