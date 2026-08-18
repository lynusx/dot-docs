---
title: PopupMenuTheme
slug: PopupMenuTheme-class
---

An inherited widget that defines the configuration for popup menus in this widget's subtree.

Values specified here are used for popup menu properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const PopupMenuTheme({
  Key? key,
  required PopupMenuThemeData data,
  required Widget child,
})
```

Creates a popup menu theme that controls the configurations for popup menus in its widget subtree.

## 静态方法

### of

```dart
PopupMenuThemeData of(BuildContext context)
```

The closest instance of this class's [data] value that encloses the given context. If there is no ancestor, it returns [ThemeData.popupMenuTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
PopupMenuThemeData theme = PopupMenuTheme.of(context);
```

## 实例属性

### data

The properties for descendant popup menu widgets.
