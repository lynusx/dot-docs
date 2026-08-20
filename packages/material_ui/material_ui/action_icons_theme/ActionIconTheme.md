---
title: ActionIconTheme
slug: ActionIconTheme-class
---

An inherited widget that overrides the default icon of [BackButtonIcon], [CloseButtonIcon], [DrawerButtonIcon], and [EndDrawerButtonIcon] in this widget's subtree.

<callout-box>

This example shows how to define custom builders for drawer and back buttons.

{@macro material_ui.dartpad_guide}

{@example /example/lib/action_buttons/action_icon_theme.0.dart#body}

</callout-box>

## 构造函数

### new

```dart
const ActionIconTheme({
  super.key,
  required ActionIconThemeData data,
  required super.child,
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
