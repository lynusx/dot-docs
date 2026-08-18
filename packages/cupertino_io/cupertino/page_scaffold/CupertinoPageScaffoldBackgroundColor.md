---
title: CupertinoPageScaffoldBackgroundColor
slug: CupertinoPageScaffoldBackgroundColor-class
---

[InheritedWidget] indicating what the current scaffold background color is for its children.

This is used by the [CupertinoNavigationBar] and the [CupertinoSliverNavigationBar] widgets to paint themselves with the parent page scaffold color when no content is scrolled under.

## 构造函数

### new

```dart
const CupertinoPageScaffoldBackgroundColor({
  required Widget child,
  required Color color,
  Key? key,
})
```

Constructs a new [CupertinoPageScaffoldBackgroundColor].

## 静态方法

### maybeOf

```dart
Color? maybeOf(BuildContext context)
```

Retrieve the [CupertinoPageScaffold] background color from the context.

## 实例属性

### color

The background color defined in [CupertinoPageScaffold].
